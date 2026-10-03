# Copilot Model Selection

## Workspace policy

CCGS custom agents omit provider-specific `model` pins. Each agent uses the model selected in the active VS Code Copilot Chat session or agent picker. Select a model available to your Copilot plan; availability and context limits can vary by account and change over time.

Agent seniority describes responsibility, not a model or billing tier. A director owns broader decisions than a specialist, but the selected Copilot model remains a user/session choice.

## Practical guidance

- Use a fast model for read-only status summaries and straightforward formatting.
- Use a general-purpose model for implementation, design authoring, and focused analysis.
- Use the strongest available reasoning model for cross-document synthesis, architecture tradeoffs, and high-stakes reviews.
- Do not claim that a role ran on a particular model unless the active Copilot session identifies it.

## Authoring and tests

New `.github/agents/*.agent.md` files should normally omit `model` unless the project deliberately requires a supported Copilot model. Structural tests should validate the agent's `name`, `description`, tools, and role boundaries; they should not depend on a provider-specific model alias.
