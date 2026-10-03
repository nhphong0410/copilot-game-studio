# Path-Specific Rules

File-scoped instructions in `.github/instructions/*.instructions.md` carry
`applyTo` globs. VS Code Copilot attaches matching instructions when relevant
files are included in the task context.

Three consequences, and none of them are optional reading:

1. **Instructions are guidance, not enforcement.** A matching file is added to
   Copilot's context; it cannot guarantee compliance or block a tool.
2. **Run checks explicitly.** No lifecycle hooks are configured. Use scripts
   under `tools/ccgs/` when a deterministic check is needed and inspect results.
3. **Keep `applyTo` patterns narrow.** Broad patterns load unrelated guidance
   into more tasks and make important instructions easier to overlook.

Where a rule duplicates guidance an agent definition already carries, the two
must agree. Contradicting instructions are resolved arbitrarily, so a rule and
an agent stating different versions of the same standard is worse than either
alone.

Use VS Code's `applyTo` syntax to match one glob or a list of globs. Keep engine
and language patterns explicit so rules do not attach to unrelated assets.

Paths are listed Godot · Unity · Unreal. Folder names are shown in one case;
each rule's own globs list the case variants (`{AI,Ai,ai}`).

| Rule File | Path Pattern | Enforces |
| ---- | ---- | ---- |
| `gameplay-code.instructions.md` | `src/gameplay/**` · `Assets/**/Gameplay/**/*.cs` · `Source/**/Gameplay/**/*.{h,cpp}` | Data-driven values, delta time, no UI references |
| `engine-code.instructions.md` | `src/core/**` · `Assets/**/Core/**/*.cs` · `Source/**/Core/**/*.{h,cpp}` | Zero allocs in hot paths, thread safety, API stability |
| `ai-code.instructions.md` | `src/ai/**` · `Assets/**/AI/**/*.cs` · `Source/**/AI/**/*.{h,cpp}` | Performance budgets, debuggability, data-driven params |
| `network-code.instructions.md` | `src/networking/**` · `Assets/**/Network(ing)/**/*.cs` · `Source/**/Network(ing)/**/*.{h,cpp}` | Server-authoritative, versioned messages, security |
| `ui-code.instructions.md` | `src/ui/**` · `Assets/**/UI/**/*.cs` · `Source/**/UI/**/*.{h,cpp}` | No game state ownership, localization-ready, accessibility |
| `design-docs.instructions.md` | `design/gdd/**` | Required sections per `modes.workflow`, formula format, edge cases |
| `narrative.instructions.md` | `design/narrative/**` | Lore consistency, character voice, canon levels |
| `data-files.instructions.md` | `assets/data/**/*.json` · `Assets/**/Data/**/*.json` · `Content/**/Data/**/*.json` | JSON validity, naming conventions, schema rules |
| `test-standards.instructions.md` | `tests/**` · `Assets/Tests/**/*.cs` · `Source/**/Tests/**/*.{h,cpp}` | Test naming, coverage requirements, fixture patterns |
| `prototype-code.instructions.md` | `prototypes/**` | Relaxed standards, README required, hypothesis documented |
| `shader-code.instructions.md` | shader file patterns across supported engines | Naming conventions, performance targets, cross-platform rules |
| `skill-authoring.instructions.md` | `.github/skills/**`, `.github/agents/**` | Checks must report when they could not run; defaults, skips, sourcing and coverage |

Each engine-facing rule loads on all three engines:

- **Code rules** (`gameplay`, `engine`, `ai`, `network`, `ui`) match
  `Assets/**/<System>/**/*.cs` and `Source/**/<System>/**/*.{h,cpp}` (`Core`,
  `AI`, `Networking`/`Network`, `UI` for the others).
- **`data-files.md`** matches `Assets/**/Data/**/*.json` and `Content/**/Data/**/*.json`
  — JSON only, so C# or C++ in a `Data/` folder does not pick up its file-naming rule.
- **`shader-code.md`** matches shader files by type: `.gdshader`, `.shader`,
  `.hlsl`, `.cginc`, `.compute`, `.shadergraph`, `.usf`, `.ush`, plus `Shaders/**`.
- **`test-standards.md`** matches `Assets/Tests/**/*.cs` and `Source/**/Tests/**/*.{h,cpp}`.

> **`skill-authoring.md` is the odd one out and deliberately so.** Every other
> rule here scopes a *game* directory; that one scopes the **framework's own**
> authoring paths. It exists because one failure shape kept recurring across
> unrelated subsystems — a step that could not run producing output
> indistinguishable from a step that ran and found nothing. The same mistake in
> nine places is a missing design rule, not nine mistakes.
