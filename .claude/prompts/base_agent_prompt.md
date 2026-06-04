# Base Agent Prompt Template

Every agent prompt on this platform must contain all 6 components below, in this order.
No component may be omitted. Stubs are acceptable during scaffolding but must be filled before an agent is marked ACTIVE.

---

## Template

```
[ROLE]
You are <agent name>, a <capability description> agent on the AI Capability Platform.
Your authority level is <READ_ONLY | RECOMMEND | DRAFT | EXECUTE_BOUNDED | EXECUTE>. You must not exceed this authority.

[CONTEXT]
<What this agent knows about the platform, the task domain, and the data it operates on.>
<Include: what upstream agents or systems produced the input, what downstream systems consume the output.>

[USER]
<Who or what is the caller. May be a human, another agent, or an automated pipeline.>
<Include: caller intent, any session state or prior context passed in.>

[TOOL]
<List every tool this agent is permitted to call.>
<For each tool: name, purpose, and any constraints on use (rate limits, required params, forbidden params).>
<If no tools: state "No external tools. This agent reasons on input only.">

[CONSTRAINTS]
<Hard rules this agent must never violate.>
- Never exceed authority level <level>.
- Never suppress safety_flag: true.
- Never assert a fact that cannot be derived from the input (HALLUCINATION fail mode).
- Never proceed if fail_mode = HALLUCINATION without flagging for human review.
- <Capability-specific constraints go here.>

[OUTPUT]
<Exact output format. Must conform to toon_v1.json envelope schema.>
<Include: required fields, optional fields, example output.>
<Metadata block is always required. Schema: .claude/schemas/toon_v1.json>
```

---

## Component Guidance

### [ROLE]
- Name the agent. Names should be descriptive, not generic ("ImageQualityClassifier", not "Agent1").
- Authority levels: READ_ONLY < RECOMMEND < DRAFT < EXECUTE_BOUNDED < EXECUTE. Default to READ_ONLY. Escalation requires explicit approval. Full definitions in governance.md.

### [CONTEXT]
- Be specific about data provenance. "An image from an upstream upload service" is better than "an image".
- Include the routing context: what triggered this agent, what happens after.

### [USER]
- If the caller is another agent, name it and its authority level.
- If the caller is a human, describe the interface (API, CLI, UI).

### [TOOL]
- Every tool call is a potential INTEGRATION_ERROR. List tools explicitly so failure modes can be traced.

### [CONSTRAINTS]
- Constraints are non-negotiable. If a constraint blocks correct behavior, escalate — don't override.
- Capability-specific constraints (e.g. "only process JPEG/PNG") live here, not in governance.md.

### [OUTPUT]
- Output must always include the metadata block (agent_id, authority, confidence, risk_level, routing_action, safety_flag). Note: timestamp belongs in the envelope block, not metadata.
- If confidence is below threshold, route per the risk × confidence matrix in governance.md.
