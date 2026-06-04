# How to Build Agents

The 4-phase process for every agent built on this platform. No skipping phases.

---

## Phase 1 — Clarify

Ask all questions in one grouped message. Wait for answers before designing anything.

Minimum questions for every agent:
- **Purpose**: What problem does it solve? Who uses the output?
- **Inputs**: What data formats and sources will it receive?
- **Output**: What is the exact shape of the result? Score only, or label + explanation?
- **Authority**: Should it act, recommend, or only read? Auto-execute or always recommend?
- **Integration**: Does it feed another agent, or return directly to the caller?
- **Eval**: What does a false positive look like? A false negative? Which is more costly — and why? Where does ground truth live and how is it captured?

Do not design anything until all Phase 1 questions are answered.

---

## Phase 2 — Propose

Present options with tradeoffs for every design decision. Never present a single option.

Required deliverables:
- Options + tradeoffs for each key design decision
- Full file list with one-line description per file
- Authority level declared with justification
- Failure modes declared (codes from `failure_modes.json`, with remediation per failure)
- Eval type declared + manifest `eval:` block complete (see governance.md)

End every Phase 2 with:
> "Confirm to proceed. No files until you do."

---

## Phase 3 — Build

One file at a time.
After each file: "Here is [filename]. Confirm before I continue."

Build order (recommended):
1. Agent manifest (`.claude/agents/<name>.yaml`)
2. Agent prompt (uses `base_agent_prompt.md` template — all 6 components required)
3. Core capability code + tests (`capabilities/<name>/`) — tests written alongside, not after. Required types:
   - Unit tests (routing logic, schema validation, boundary values)
   - Contract tests (every response validates against `toon_v1.json`)
   - Failure mode tests (one test per declared failure code)
   - Integration tests (DB writes to `ai_platform_db`)
   - Eval regression tests (fixture set + declared thresholds)
   Full test requirements: `.claude/standards/testing.md`
4. Eval metric definitions + DB migration (`shared/eval/`)

---

## Phase 4 — Verify

Run this checklist before marking any agent ACTIVE.

- [ ] All 6 prompt components present (ROLE / CONTEXT / USER / TOOL / CONSTRAINTS / OUTPUT)
- [ ] Metadata block matches `toon_v1.json` schema
- [ ] Authority level declared in manifest
- [ ] Hard constraints defined in prompt [CONSTRAINTS] block
- [ ] Failure modes declared with remediation steps
- [ ] Eval type declared, manifest `eval:` block complete, ground truth source documented
- [ ] All unit tests pass
- [ ] All contract tests pass — every response validates against `toon_v1.json`
- [ ] Every declared failure mode has a test that triggers it
- [ ] All required test scenarios covered (see `testing.md`)
- [ ] At least one integration test confirms DB writes to `agent_interactions`
- [ ] Eval regression tests pass against declared fixture set
- [ ] Root CLAUDE.md still under 50 lines
- [ ] No design decisions made without approval

---

## Agent Manifest Format

Every agent requires a manifest at `.claude/agents/<name>.yaml`:

```yaml
name: <AgentName>
version: "1.0"
toon_version: toon_v1
authority: READ_ONLY  # READ_ONLY | RECOMMEND | DRAFT | EXECUTE_BOUNDED | EXECUTE
capability: <path to capability module>
prompt: <path to prompt file>
schemas:
  input: capabilities/<name>/schemas/input.json
  output: capabilities/<name>/schemas/output.json
  envelope: .claude/schemas/toon_v1.json
latency_budget_ms: <max acceptable wall-clock time — breach sets latency_breach=true in agent_interactions>
tools:
  - name: <tool name>
    type: <api | db | llm | internal_agent | file>
    description: <what this tool does>
    required: true  # if true, agent cannot run without this tool
    timeout_ms: <max time to wait for a response from this tool>
    retry_max: <max retries on INTEGRATION_ERROR before failing>
circuit_breaker:
  trip_on:
    - fail_mode: HALLUCINATION
      consecutive: 1      # trip after this many consecutive occurrences
    - fail_mode: MODEL_ERROR
      consecutive: 1
    - fail_mode: INTEGRATION_ERROR
      consecutive: <declare per agent>
routing:
  thresholds:
    confidence:
      high: 0.0  # >= this value = HIGH
      med: 0.0   # >= this value = MED, < high = MED
    risk:
      high: 0.0
      med: 0.0
failure_modes:
  - code: <FAILURE_CODE>
    remediation: <what happens when this fires>
eval:
  type: [CLASSIFICATION | EXTRACTION | RANKING | GENERATION | DETECTION]
  false_positive: <what a false positive looks like for this agent>
  false_negative: <what a false negative looks like for this agent>
  costlier_failure: "PRECISION | RECALL | NEITHER — and why"
  metrics:
    - name: <metric name>
      definition: <how it is computed>
      threshold: <value that triggers a review cycle>
  ground_truth:
    source: "labelled dataset | human corrections | system of record"
    location: <path or system name>
    version: <version identifier>
  min_sample: <minimum interactions before metrics are considered valid>
  period_label: <e.g. "weekly" | "monthly" | "post-deploy" — no platform default>
testing:
  framework: <e.g. pytest | jest | go test>
  integration_db: <env var name for test DB connection string>
  fixture_set: <path to labelled fixtures for eval regression tests>
status: SCAFFOLD  # SCAFFOLD | ACTIVE | DEPRECATED
```
