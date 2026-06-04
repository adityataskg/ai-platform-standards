# AI Capability Platform — Root

Aditya's personal AI capability platform. A reusable layer of AI-powered microservices and
shared infrastructure that any project can call into.

## Directory Map

| Path | Purpose |
|---|---|
| `.claude/standards/` | Code style, communication, and workflow rules |
| `.claude/agents/` | Agent manifests (.yaml) |
| `.claude/skills/` | Reusable skill modules (.md) |
| `.claude/prompts/` | Base agent prompt template + agent build guide |
| `.claude/schemas/` | TOON envelope schema + failure mode taxonomy |
| `.claude/infra/` | Governance standards; logging + eval DB schemas live in `shared/` |
| `capabilities/` | Individual AI capability modules; capability-specific schemas live here (sidecar pattern) |
| `shared/` | Cross-capability logging and eval infrastructure |

## Standards & Governance

- Code style → `.claude/standards/code_style.md`
- Testing standards → `.claude/standards/testing.md`
- Dev norms (human-Claude) → `.claude/standards/dev_norms.md`
- Agent communication standards → `.claude/standards/comms.md`
- Agent governance + risk matrix → `.claude/infra/governance.md`
- Agent build process → `.claude/prompts/how_to_build_agents.md`

## Hard Constraints — Always In Context

- Never create files before Phase 2 proposal is approved
- Never present a single option for any design decision
- Never set agent authority above READ_ONLY without explicit approval
- Never suppress `safety_flag: true` in metadata
- Never proceed if `fail_mode = HALLUCINATION` without human review
- Never force a failure mode into the wrong category — extend `failure_modes.json` instead
- Only LOW risk can be AUTO_EXECUTE
- Root CLAUDE.md stays under 50 lines
