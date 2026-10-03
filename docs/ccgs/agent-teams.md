# Multi-Agent Coordination

The `team-*` skills are guided workflows in Copilot Chat. They organize work by
role and identify which workspace custom agents to consult from `.github/agents/`.
The parent chat remains responsible for collecting results and sequencing steps.

## Use multiple agents when

- Work spans independent subsystems that can be reviewed separately
- A feature needs distinct design, implementation, and QA perspectives
- The workflow benefits from a specialist's isolated context

## Keep work sequential when

- One role's output is required before another can begin
- Multiple agents would edit the same files
- The task is small enough for one agent to complete and verify

This repository does not configure persistent cross-session teams or a shared
task list. Do not imply work was delegated or run in parallel unless the current
Copilot session actually did so.
