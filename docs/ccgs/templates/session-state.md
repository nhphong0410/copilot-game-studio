# Active Session State — [project or branch]

<!--
  THE CONTRACT. Read this before editing the file or any script that consumes it.

  This file has TWO regions and they are not interchangeable:

     1. The CHECKPOINT region below (STATUS + CHECKPOINT blocks) is the part
       a returning Copilot chat or a human reads. Keep it BOUNDED BY
       CONSTRUCTION: under ~25 lines. OVERWRITE it on every update, never append.

     2. Everything after `<!-- /CHECKPOINT -->` is free-form narrative for humans
       and returning agents that need detail. Read it explicitly when useful.

  Why the split exists: before it, `active.md` was one append-only file doing
  both jobs. It reached 712 lines / 44 KB, and readers needed different slices.
  Named regions make the small resumable checkpoint explicit.

  ROTATION. When the narrative below grows past ~200 lines, move it to
  `production/session-logs/` and start it fresh:
      bash tools/ccgs/rotate-session-state.sh
  Nothing is lost — and the commit history already records most of what the
  narrative repeats.
-->

<!-- STATUS -->
Epic:
Feature:
Task:
<!-- /STATUS -->

<!-- CHECKPOINT -->
**Updated:** [YYYY-MM-DD]
**Branch:** `[branch]`
**Current task:** [one line — what is actively being worked on]
**Next step:** [one line — the very next action, concrete enough to resume cold]
**Blocked on:** [one line, or `nothing`]
**Files in progress:** [paths, comma-separated, or `none`]
**Run result:** [`/dev-story` writes its `Run result:` line here, verbatim, for `/story-done` to read; other writers leave this line out]
**Open questions:** [one line each, or `none`]
<!-- /CHECKPOINT -->

---

## Notes

[Free-form. Decisions and their rationale, what was tried and rejected, context
that would be expensive to reconstruct. Not machine-read — write for the person
or agent picking this up cold.]

<!--
  FIELD NOTES

  STATUS block
    Supplies the status breadcrumb (`Combat System > Melee > Hitboxes`) at
    Production / Polish / Release stage. All three fields are optional. Keep
    the markers for readers that parse the checkpoint.

  CHECKPOINT block
    The recovery payload. A new Copilot session can read this block to resume
    work; keep it short regardless of how long the narrative gets.

    Write it so a cold reader can resume without reading anything else. "Current
    task: fixing the thing" is useless; "Current task: wiring modes.rigor into
    /gate-check section 6.4" is not.
-->
