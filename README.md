# Copilot Game Studio

Copilot Game Studio is a GitHub Copilot customization of
[Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
for developing games with VS Code. It adapts the original agent-team concept to
Copilot custom agents, workspace skills, file-scoped instructions, slash commands,
and explicit project configuration.

This repository is a reusable game-development framework, not a configured game
project. It does not assume a specific engine or contain a gameplay implementation.
The maintained framework sources live under `.github/`, `docs/ccgs/`, and
`tools/ccgs/`.

## What This Framework Provides

- **49 specialized custom agents** organized across directors, department leads,
  specialists, and engine-specific roles.
- **Workspace skills** for brainstorming, design, architecture, implementation,
  planning, QA, release, live operations, and project maintenance.
- **File-scoped Copilot instructions** that apply repository rules based on the
  files being edited.
- **Slash-command workflows** for moving a project from an initial concept through
  production and release.
- **Engine-aware configuration** for Godot, Unity, or Unreal Engine.
- **Templates and scripts** for design documents, architecture decisions,
  traceability, workflow gates, configuration resolution, and repository checks.
- **A testing framework** for validating skills and agents.

## Copilot Adaptation

The original Claude-Code-Game-Studios project was reorganized and adapted for
GitHub Copilot as follows:

- Claude-style agents become VS Code custom agents in `.github/agents/`.
- Reusable workflows become workspace skills in `.github/skills/`.
- Project and file-area rules become instruction files in
  `.github/instructions/`.
- Workspace guidance is centralized in `.github/copilot-instructions.md`.
- Project settings are resolved from `project.yaml`, with optional
  developer-specific overrides in `project.local.yaml`.
- Framework scripts remain explicit tools under `tools/ccgs/`; no lifecycle hooks
  run automatically.

The adaptation preserves the studio-oriented collaboration model: directors
coordinate leads, leads own departments, and specialists execute domain-specific
work. Agents request decisions and approval when the next step changes project
direction.

## Quick Start

### Requirements

- VS Code with GitHub Copilot Chat
- Git
- Python 3
- Bash, such as Git Bash on Windows

### Use the Framework

1. Open this repository in VS Code.
2. Open Copilot Chat and confirm that workspace agents and `/` skills are
   available.
3. Run `/start` for onboarding and workflow selection.
4. For a new project, run `/setup-engine` to select and configure an engine.
5. Use `/help` at any time to determine the next appropriate workflow.

The default rigor mode is minimal. It uses this direct path:

1. `/setup-engine`
2. `/brainstorm`
3. `/create-stories`
4. `/dev-story`, then `/story-done`, for each story

Use `/settings` to raise rigor when the project needs GDDs, architecture decisions,
formal gates, sprints, or other release discipline.

## Common Workflows

| Command | Purpose |
| --- | --- |
| `/start` | Onboard and route a new or existing project |
| `/help` | Recommend the next step |
| `/brainstorm` | Develop a game concept |
| `/setup-engine` | Configure the selected engine and version |
| `/map-systems` | Decompose a concept into systems and dependencies |
| `/design-system` | Author a system-level GDD |
| `/create-architecture` | Author the technical architecture |
| `/architecture-decision` | Create an Architecture Decision Record |
| `/create-stories` | Break approved work into implementable stories |
| `/dev-story` | Implement a selected story |
| `/story-done` | Verify completion and identify the next story |
| `/gate-check` | Validate readiness to advance between phases |
| `/code-review` | Review implementation quality |
| `/release-checklist` | Validate pre-release readiness |

## Project Layout

```text
.github/
  agents/                 # 49 custom agent definitions
  skills/                 # Workspace workflows and resources
  instructions/           # File-scoped repository rules
  copilot-instructions.md # Workspace-wide Copilot guidance
docs/
  ccgs/                   # Framework docs, workflow catalog, and templates
  engine-reference/       # Version-pinned engine reference material
  architecture/           # Project architecture decisions and traceability
tools/
  ccgs/                   # Explicitly invoked framework scripts
project.yaml              # Source of truth for framework and project settings
design/                   # Game briefs, GDDs, narrative, levels, and UX
src/                      # Game source code after an engine is configured
assets/                   # Art, audio, shaders, VFX, and data
tests/                    # Automated and manual test evidence
production/               # Epics, stories, sprints, milestones, and releases
prototypes/               # Throwaway or vertical-slice prototypes
```

Directories should be created as needed rather than all on day one. The
`project.yaml` file defines framework and project configuration; no game engine
is configured in the base checkout.

## Documentation

- [Quick start guide](docs/ccgs/quick-start.md)
- [Complete workflow guide](docs/WORKFLOW-GUIDE.md)
- [Agent roster](docs/ccgs/agent-roster.md)
- [Team orchestration](docs/ccgs/agent-teams.md)
- [Workflow catalog](docs/ccgs/workflow-catalog.yaml)
- [Configuration resolution](docs/ccgs/config-resolution.md)
- [Directory structure](docs/ccgs/directory-structure.md)
- [Collaborative design principle](docs/COLLABORATIVE-DESIGN-PRINCIPLE.md)
- [Skill testing framework](CCGS%20Skill%20Testing%20Framework/README.md)

## Attribution

This project is derived from
[Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
by Donchitos and is customized for GitHub Copilot. Its customization preserves
the original project's role-based game studio and workflow concepts while
adapting them to Copilot workspace conventions.
