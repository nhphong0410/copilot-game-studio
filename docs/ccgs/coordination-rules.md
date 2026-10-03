# Agent Coordination Rules

1. **Vertical Delegation**: Leadership agents delegate to department leads, who
   delegate to specialists. Never skip a tier for complex decisions.
2. **Horizontal Consultation**: Agents at the same tier may consult each other
   but must not make binding decisions outside their domain.
3. **Conflict Resolution**: When two agents disagree, escalate to the shared
   parent. If no shared parent, escalate to `creative-director` for design
   conflicts or `technical-director` for technical conflicts.
4. **Change Propagation**: When a design change affects multiple domains, the
   `producer` agent coordinates the propagation.
5. **No Unilateral Cross-Domain Changes**: An agent must never modify files
   outside its designated directories without explicit delegation.

## Copilot Model Selection

Choose the model in the active VS Code Copilot session. Workspace agents do not
pin a model; their role and tool boundaries are defined in
`.github/agents/*.agent.md` and are independent of the selected model.

## Subagents vs Agent Teams

This project uses two distinct multi-agent patterns:

### Copilot Custom Agents
Spawned via the agent tool from within Copilot Chat. Skills may direct the
parent agent to consult specialist roles; the parent collects results and
continues the workflow. The `agents` frontmatter field restricts which custom
agents a role may delegate to.

**When to spawn in parallel**: If two subagents' inputs are independent (neither
needs the other's output to begin), spawn both `Agent` calls simultaneously
rather than waiting. Example: `/review-all-gdds` **Phase 2** (consistency) and
**Phase 3** (design theory) are independent — spawn both at the same time.
Phase 1 loads the GDDs and both depend on it, so it is the one phase here that
must NOT be parallelised.

### Cross-Session Teams
This workspace does not configure persistent cross-session teams or a shared
task list. See `docs/ccgs/agent-teams.md` for the supported coordination model.

## Parallel Task Protocol

When an orchestration skill spawns multiple independent agents:

1. Issue all independent `Agent` calls before waiting for any result
2. Collect all results before proceeding to dependent phases
3. If any agent is BLOCKED, surface it immediately — do not silently skip
4. Always produce a partial report if some agents complete and others block
