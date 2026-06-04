# Agent Communication Standards

Standards for how agents on this platform communicate — with callers, with each other, and in responses.

## Status: Stub

Agent communication standards are defined here as capabilities are built.
First standards will be established during LLM Image Detector build (Phase 1).

## Principles (placeholder)

- All inter-agent communication uses TOON envelopes → `.claude/schemas/toon_v1.json`
- Every agent response must include a metadata block (schema in toon_v1.json)
- Agents must never suppress `safety_flag: true`
- Agents must declare their authority level in every manifest

## To Be Defined

- Response verbosity standards per authority level
- Escalation language and triggers
- Error message conventions
- Confidence expression format
