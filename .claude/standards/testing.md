# Testing Standards

Testing standards for the AI Capability Platform.
These apply to every agent and every capability module, regardless of language or framework.

---

## Principles

- Tests are written before or alongside implementation. Not after.
- No agent is marked ACTIVE without all required tests passing.
- Tests must be deterministic. Non-deterministic tests (e.g. live model calls without fixtures) must be clearly isolated and opt-in.
- Tooling is declared per-capability in the agent manifest. No platform prescription on framework.
- Mocking is permitted for external services and model calls in unit tests. Integration tests must use real connections.

---

## Test Types

### 1. Unit Tests

Cover pure functions and isolated logic. No I/O, no DB, no model calls.

What to test:
- Routing logic: given confidence X and risk Y, does the agent produce the correct `routing_action`?
- Schema validation: does a well-formed payload pass `toon_v1.json` validation? Does a malformed one fail?
- Confidence and risk boundary values: 0, 1, threshold boundaries declared in the manifest
- Field extraction, transformation, or scoring logic in capability code

### 2. Contract Tests

Verify every agent response conforms to the TOON envelope schema.

What to test:
- Every response validates against `.claude/schemas/toon_v1.json`
- All required metadata fields are present: `agent_id`, `authority`, `confidence`, `risk_level`, `routing_action`, `safety_flag`
- `authority` value matches the level declared in the manifest
- `safety_flag: true` forces `routing_action: RED` — no exceptions

### 3. Failure Mode Tests

Every failure mode declared in the agent manifest must have a test that triggers it.

What to test:
- Each declared failure code fires under the right conditions
- When `fail_mode = HALLUCINATION`: `routing_action` is RED, `safety_flag` is true, no output is forwarded
- When `fail_mode = MODEL_ERROR`: same as HALLUCINATION handling
- When `fail_mode = SCHEMA_ERROR`: raw output is logged, ERROR message_type returned, payload not forwarded
- When `fail_mode = INTEGRATION_ERROR`: retry logic fires (up to declared max), ERROR envelope returned if retries exhausted
- When `fail_mode = DATA_QUALITY_ERROR`: input rejected with descriptive ERROR envelope, no inference attempted

### 4. Integration Tests

Full agent invocation against real infrastructure. Must not use mocks for DB or external services.

What to test:
- Agent invocation writes a record to `agent_interactions` in `ai_platform_db`
- `confidence`, `risk_level`, `routing_action`, `reasoning_content` are stored correctly
- A review event writes a record to `agent_reviews` with correct FK linkage
- Eval metrics are computed and written to `agent_eval_metrics`

Integration tests require a running instance of `ai_platform_db`.
Use a dedicated test database — never run integration tests against production.

### 5. Eval Regression Tests

Verify that eval metrics do not degrade unexpectedly across builds.

What to test:
- A labelled fixture set produces metric values within declared thresholds
- Ground truth version is recorded correctly on each metric write
- `min_sample` is respected — metrics are not computed on fewer interactions than declared
- A > 10% metric degradation triggers the escalation path (platform-wide floor)

---

## Required Test Scenarios — Every Agent

These scenarios must be covered regardless of capability type:

| Scenario | What to assert |
|---|---|
| `confidence = 0` | `routing_action` follows the matrix for the agent's declared LOW threshold |
| `confidence = 1` | `routing_action` follows the matrix for the agent's declared HIGH threshold |
| `risk_level = 0` | Agent may reach AUTO_EXECUTE if confidence is also HIGH |
| `risk_level = 1` | `routing_action` is never AUTO_EXECUTE |
| `safety_flag = true` | `routing_action` is RED regardless of confidence and risk |
| `fail_mode = HALLUCINATION` | `routing_action: RED`, `safety_flag: true`, output not forwarded |
| `fail_mode = MODEL_ERROR` | Same as HALLUCINATION |
| Malformed input | `fail_mode: DATA_QUALITY_ERROR`, input rejected, no inference |
| Invalid TOON output | `fail_mode: SCHEMA_ERROR`, raw output logged, ERROR envelope returned |

---

## Coverage Gate — Required Before ACTIVE

An agent cannot be marked ACTIVE unless all of the following pass:

- [ ] All unit tests pass
- [ ] All contract tests pass — every response validates against `toon_v1.json`
- [ ] Every declared failure mode has a test that triggers it
- [ ] All required scenarios in the table above are covered
- [ ] At least one integration test confirms DB writes to `agent_interactions`
- [ ] Eval regression tests pass against the declared fixture set

---

## Tooling

Testing framework and tooling are declared per-capability in the agent manifest:

```yaml
testing:
  framework: <e.g. pytest, jest, go test>
  integration_db: AI_PLATFORM_TEST_DB_URL  # standard platform env var; never use AI_PLATFORM_DB_URL in tests
  fixture_set: <path to labelled fixtures used in eval regression tests>
```

No platform prescription on framework. The platform enforces what is tested, not how.
