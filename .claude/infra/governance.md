# Agent Governance Standards

Rules that apply to every agent on the platform, regardless of capability.

---

## Authority Levels

Default authority level is READ_ONLY if not declared in the manifest.
Escalation above READ_ONLY requires explicit approval.

| Level | What the agent can do | Typical use |
|---|---|---|
| `READ_ONLY` | Observe, classify, report. No actions taken. | Risk scorer, image classifier |
| `RECOMMEND` | Produce a recommendation for a human or downstream system to act on. | Fraud signal agent, routing suggester |
| `DRAFT` | Produce artifacts for human review. Nothing is committed, sent, or executed. | Code generator, report writer, prompt builder |
| `EXECUTE_BOUNDED` | Act autonomously within pre-approved bounds declared in the agent manifest. Escalates outside them. | Auto-approve invoices under threshold, escalate above |
| `EXECUTE` | Act autonomously without bounds. Requires explicit approval and documented justification. | Payment trigger, DB write, external API call |

### Authority Rules

- DRAFT agents must define what "human review" means in their manifest.
- EXECUTE_BOUNDED agents must declare bounds explicitly in their manifest — no bounds declaration means the level is invalid.
- EXECUTE agents must document justification in their manifest.
- EXECUTE and EXECUTE_BOUNDED agents must define a HITL (human-in-the-loop) gate.

---

## Risk × Confidence Routing Framework

Confidence and risk are expressed as numbers 0–1 in the TOON metadata block.

**Thresholds are declared per agent in the agent manifest** — not set globally here.
Each agent defines its own HIGH/MED/LOW bucket boundaries based on its capability and cost of error.

The routing action values are:

| Action | Meaning |
|---|---|
| `AUTO_EXECUTE` | System may act without human review. |
| `YELLOW` | Human review recommended before acting. |
| `RED` | Human review required. Do not act. |

The routing matrix shape is fixed:

```
                  CONFIDENCE
              LOW    MED    HIGH
       LOW  | YEL  | GRN  | GRN  |
RISK   MED  | RED  | YEL  | YEL  |
       HIGH | RED  | RED  | YEL  |
```

**Platform hard rule**: Only LOW risk can be AUTO_EXECUTE. HIGH risk + HIGH confidence = YELLOW. Never AUTO.
GRN maps to AUTO_EXECUTE. YEL maps to YELLOW. RED maps to RED.

---

## Schema Versioning Policy

`toon_v1.json` will evolve. When it does, all agents in production must migrate.

### What Counts as a Breaking Change

- Removing or renaming a required field
- Changing the type of an existing field
- Removing an enum value agents already emit

Non-breaking (additive only):
- Adding an optional field
- Adding a new enum value
- Clarifying a description

### Migration Policy

- Breaking changes increment the version (`toon_v1` → `toon_v2`) and require a migration plan before any agent is updated.
- Every agent manifest declares the TOON version it targets (`toon_version: toon_v1`).
- No breaking change lands until all active agents have a migration path documented.
- N-1 adapter: build when the first breaking change actually arrives, not before.

---

## Capability-Local Schemas (Sidecar Pattern)

Only two schemas are platform-wide and live in `.claude/schemas/`:
- `toon_v1.json` — the communication envelope
- `failure_modes.json` — the failure taxonomy

**Capability-specific payload schemas** live inside the capability's own folder:

```
capabilities/<name>/
└── schemas/
    ├── input.json     ← shape of payload.input for this agent
    └── output.json    ← shape of payload.output for this agent
```

The agent manifest references these local paths. This keeps capability code self-contained and prevents `.claude/schemas/` from accumulating agent-specific schemas as the platform scales.

---

## Circuit Breaker Policy

A circuit breaker prevents the platform from invoking a known-failing agent.

Every agent declares circuit breaker configuration in its manifest — consecutive failure threshold and which failure codes trip the breaker. There is no platform default.

When tripped:
1. Platform intercepts all calls to that agent
2. Returns a TOON ERROR envelope with `routing_action: RED`
3. Agent is held until a human clears the breaker

Circuit breaker state is stored in `ai_platform_db` in `agent_circuit_breaker_state`. Implementation is deferred until the first capability is built, but the table schema is defined below so migrations can be written without re-designing it.

### Table: `agent_circuit_breaker_state`

One row per agent per fail mode. Updated on each qualifying failure event and when a human clears the breaker.

| Column | Type | Description |
|---|---|---|
| `agent_id` | TEXT | Agent this state belongs to |
| `fail_mode` | TEXT | Failure mode being tracked (from failure_modes.json) |
| `status` | TEXT | CLOSED (normal) or OPEN (tripped) |
| `consecutive_failures` | INT | Current consecutive failure count for this fail_mode |
| `tripped_at` | TIMESTAMPTZ (nullable) | When the breaker last tripped |
| `cleared_at` | TIMESTAMPTZ (nullable) | When a human last cleared the breaker |
| `cleared_by` | TEXT (nullable) | Human ID or system that cleared it |

Primary key: `(agent_id, fail_mode)`. Migration lives in `shared/logging/`.

---

## Platform Database

All platform tables live in a shared relational database: `ai_platform_db`.

### Connection Env Vars

| Env Var | Purpose |
|---|---|
| `AI_PLATFORM_DB_URL` | Production / staging connection string |
| `AI_PLATFORM_TEST_DB_URL` | Test database — used by integration tests only; never production |

### Migration File Locations

| Path | Tables |
|---|---|
| `shared/logging/` | `agent_interactions`, `agent_reviews`, `agent_circuit_breaker_state` |
| `shared/eval/` | `agent_eval_metrics` |

Migration tooling is not prescribed by the platform. Declare tooling in `shared/` when first implemented.

---

## Interaction Logging Requirements

Every agent interaction must be logged. Logging is not optional.

All interaction data is stored in the **platform database** (`ai_platform_db`).
This is a shared relational database — all agents from all projects write here.
`project_id` and `session_id` are sourced from `envelope.project_id` and `envelope.session_id` in the TOON message and stored in `agent_interactions` to link each invocation back to project domain records.

### Table: `agent_interactions`

One row per agent invocation.

| Column | Type | Description |
|---|---|---|
| `interaction_id` | UUID PK | Unique ID for this invocation |
| `agent_id` | TEXT | Agent that handled this interaction |
| `project_id` | TEXT | Project that invoked the agent |
| `session_id` | TEXT (nullable) | Caller's session or conversation ID — links to project domain records |
| `timestamp` | TIMESTAMPTZ | When the interaction occurred |
| `input_raw` | JSONB | Full input payload received by the agent |
| `output_raw` | JSONB | Full output payload produced by the agent |
| `confidence` | FLOAT | Confidence score (0–1) |
| `risk_level` | FLOAT | Risk score (0–1) |
| `routing_action` | TEXT | AUTO_EXECUTE / YELLOW / RED |
| `reasoning_available` | BOOLEAN | Whether the model produced reasoning |
| `reasoning_content` | TEXT (nullable) | Chain of thought or rationale, if available |
| `latency_ms` | INT (nullable) | Wall-clock time from invocation to response |
| `prompt_tokens` | INT (nullable) | Token count for the prompt sent to the model |
| `completion_tokens` | INT (nullable) | Token count for the model's completion |
| `latency_breach` | BOOLEAN | True when latency_ms exceeds the agent's declared latency_budget_ms. Set at log time by the platform. |

### Table: `agent_reviews`

One row per review event. Only created when a review occurs — not every interaction is reviewed.
Links back to `agent_interactions` via `interaction_id`.

| Column | Type | Description |
|---|---|---|
| `review_id` | UUID PK | Unique ID for this review |
| `interaction_id` | UUID FK | References `agent_interactions.interaction_id` |
| `reviewer` | TEXT | Human ID or system name |
| `decision` | TEXT | ACCEPTED / REJECTED / MODIFIED |
| `corrections` | JSONB (nullable) | What was changed — only populated when decision = MODIFIED |
| `reviewed_at` | TIMESTAMPTZ | When the review occurred |

---

## Eval Standards

Every agent must answer these four questions before being marked ACTIVE.
The answers differ by agent. The questions are universal.

1. What does a false positive look like for this agent?
2. What does a false negative look like for this agent?
3. Which is more costly — and why?
4. Where does ground truth live and how is it captured?

From these answers the agent declares its eval type and metrics.
The platform enforces declaration and storage. Not which metrics.

### Eval Types

Agents declare one or more eval types in their manifest.

| Eval Type | When It Applies | Canonical Metrics |
|---|---|---|
| `CLASSIFICATION` | Agent produces yes/no or categorical labels | Precision, Recall, Weighted F1 |
| `EXTRACTION` | Agent pulls field values from documents or images | Field accuracy rate, exact match rate |
| `RANKING` | Agent scores or orders a list | Rank correlation, NDCG |
| `GENERATION` | Agent produces artifacts for human review | Human review score, format compliance rate |
| `DETECTION` | Agent identifies anomalies or signals in data | False positive rate, miss rate |

More than one eval type can apply to a single agent.

### What Every Agent Must Declare In Its Manifest

```yaml
eval:
  type: [CLASSIFICATION | EXTRACTION | RANKING | GENERATION | DETECTION]
  false_positive: "description of what a false positive means here"
  false_negative: "description of what a false negative means here"
  costlier_failure: "PRECISION | RECALL | NEITHER — and why"
  metrics:
    - name: "metric name"
      definition: "how it is computed"
      threshold: "value that triggers a review cycle"
  ground_truth:
    source: "labelled dataset | human corrections | system of record"
    location: "path or system name"
    version: "version identifier"
  min_sample: <minimum interactions before metrics are considered valid — no platform default>
  period_label: <e.g. "weekly" | "monthly" | "post-deploy" — no platform default>
```

### Table: `agent_eval_metrics`

Computed metrics stored in `ai_platform_db`. Schema and migrations in `shared/eval/`.
One row per metric per agent per period.

| Column | Type | Description |
|---|---|---|
| `metric_id` | UUID PK | Unique ID |
| `agent_id` | TEXT | Agent this metric belongs to |
| `metric_name` | TEXT | Name declared in the agent manifest |
| `metric_value` | FLOAT | Computed value for this period |
| `period_start` | DATE | Start of the measurement window |
| `period_end` | DATE | End of the measurement window |
| `period_label` | TEXT | Human-readable label (e.g. "weekly", "monthly", "post-deploy") |
| `sample_count` | INT | Number of interactions in this period |
| `ground_truth_version` | TEXT | Version of ground truth used |
| `computed_at` | TIMESTAMPTZ | When this metric was computed |

Period length is declared per agent in the manifest. There is no platform-mandated period length.

### Drift Detection

Metrics are only valid after `min_sample` interactions.
Period length is declared per agent in the manifest — there is no platform-mandated window.
Every agent declares its own review thresholds in its manifest.
When a threshold is crossed, a review cycle is triggered.

Platform-wide floor — always applies regardless of agent declaration:
- Any metric degrading > 10% in one period → immediate escalation

### Ground Truth Requirements

Ground truth source must be declared and versioned.
Acceptable sources:
- Labelled dataset (static, versioned)
- Human corrections captured at runtime
- Verified system-of-record data

If ground truth changes, prior metrics are not comparable.
Rebase required before metrics are considered valid again.

---

## Metadata Block Requirements

Every agent response must include a metadata block conforming to `toon_v1.json`.
Required fields: `agent_id`, `authority`, `confidence`, `risk_level`, `safety_flag`, `routing_action`.

`safety_flag: true` must never be suppressed. If set, routing_action must be RED regardless of confidence.

---

## Failure Mode Handling

Failure codes are defined in `.claude/schemas/failure_modes.json`.

| Code | requires_human_review | retryable |
|---|---|---|
| LLM_ERROR | No | Yes |
| SCHEMA_ERROR | No | No |
| HALLUCINATION | **Yes** | No |
| CONTEXT_LOSS | No | Yes |
| INTEGRATION_ERROR | No | Yes |
| DATA_QUALITY_ERROR | No | No |
| MODEL_ERROR | **Yes** | No |

If `fail_mode = HALLUCINATION` or `MODEL_ERROR`: stop, set `routing_action: RED`, set `safety_flag: true`, escalate.
Never force a failure into the wrong category — extend `failure_modes.json` instead.

---

## Platform Hard Constraints

- Never create files before Phase 2 proposal is approved
- Never present a single option for any design decision
- Never set authority above READ_ONLY without explicit discussion
- Never suppress `safety_flag: true` in metadata
- Never proceed if `fail_mode = HALLUCINATION` without human review
- Never force a failure mode into the wrong category
- Only LOW risk can be AUTO_EXECUTE
- Root CLAUDE.md stays under 50 lines
