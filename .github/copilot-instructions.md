# Copilot Instructions

This repository is a Copilot-first game-development framework, not a game project. Its maintained agent, skill, instruction, and workflow sources are under `.github/`, `docs/ccgs/`, and `tools/ccgs/`.

## Working in This Repository

- Read the relevant files in `docs/ccgs/` and `.github/instructions/` before changing framework behavior.
- The 49 workspace custom agents in `.github/agents/*.agent.md` contain their complete role contracts. The 74 skills in `.github/skills/<name>/SKILL.md` contain the workflows and linked resources.
- Follow the repository collaboration protocol: explain proposed changes and affected paths, then get the user's approval before editing files. Do not commit unless asked.
- This checkout has no configured game engine or game implementation. Do not assume Godot, Unity, Unreal, or a gameplay code root; inspect `project.yaml` first.
- No lifecycle hooks are configured. Scripts under `tools/ccgs/` run only when explicitly invoked; do not claim that a check or gate ran unless it actually did.
- Do not claim tests or validation passed unless they were run successfully. If no applicable test exists, say so.

## Copilot Skills and Tools

- Use only tools exposed by the current Copilot session. When a workflow requires a decision, ask the user directly in chat.
- Resolve project settings from `project.yaml` and `docs/ccgs/config-resolution.md`. To inspect the effective values, run `bash tools/ccgs/config-helper.sh resolve_config --keys <comma-separated-keys>` from the repository root and use its output.
- Skill workflows may name an explicit `Copilot terminal step`; run it when its output is required. Missing output is not evidence that the check passed.
- Use `.github/instructions/*.instructions.md` for file-scoped standards; their `applyTo` patterns determine where they apply.

## Code Changes

- Preserve the existing architecture and naming. Keep changes focused, update the owning documentation when behavior changes, and use existing scripts and tests where available.
- Before suggesting engine-specific APIs, check the matching pinned reference under `docs/engine-reference/` and confirm that an engine is configured.