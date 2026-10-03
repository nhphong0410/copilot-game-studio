# Copilot Instructions

This repository is an AI-assisted game-development framework, not a game project. Its canonical project guidance, agents, skills, hooks, and scripts live under `CLAUDE.md` and `.claude/`.

## Working in This Repository

- Read `CLAUDE.md` and the relevant `.claude/docs/` or `.claude/rules/` files before making a change. The `@path` imports in `CLAUDE.md` are Claude Code syntax; open the referenced files when their guidance matters.
- Keep Claude Code support intact. Add Copilot-specific configuration under `.github/`; do not rename or rewrite `.claude/` files as part of a Copilot change.
- This checkout has no configured game engine or game implementation. Do not assume Godot, Unity, Unreal, or a gameplay code root; inspect `project.yaml` first.
- Follow the repository's collaboration protocol: explain the proposed changes and affected paths, then get the user's approval before editing files. Do not commit unless asked.
- Do not claim a test, hook, engine check, or validation ran unless it actually ran successfully. If no applicable test exists, say so.

## Agents and Skills

- Workspace custom agents are in `.github/agents/*.agent.md`. Each is a Copilot entry point for the matching canonical role in `.claude/agents/`; read that role file before taking on the role.
- VS Code can discover the existing skills under `.claude/skills/`. Read the skill's `SKILL.md` and its referenced resources when a task matches it.
- Claude Code's `allowed-tools`, `model`, `Agent`, and `AskUserQuestion` metadata does not configure or enforce Copilot tools. Use only tools exposed by the current Copilot session. Ask the user directly in chat when the role or workflow requires a decision.
- Lines beginning with Claude's dynamic shell-injection syntax (`!` followed by a backtick command) are not pre-executed by Copilot. Do not treat their output as available. When needed, resolve the same information by reading `project.yaml` and `.claude/docs/config-resolution.md`, or run the referenced helper only if the current environment supports it.
- Claude Code hooks in `.claude/settings.json` do not run automatically in Copilot. Run a relevant check explicitly and report its result; never imply a hook blocked or validated an operation unless you observed that happen.

## Code Changes

- Follow the path-specific standards in `.claude/rules/` and `.claude/docs/coding-standards.md`.
- Preserve the existing architecture and naming. Keep changes focused, update the owning documentation when behavior changes, and use existing scripts and tests where available.
- Before suggesting engine-specific APIs, check the matching pinned reference under `docs/engine-reference/` and confirm that an engine is actually configured.