---
name: project_forms_prereqs_plan
description: COMPLETE and CLOSED 2026-12-26. Plan for the top two todo items (the forms prerequisites): removed the pre-configured Tab/Enter/Backspace shuffle keys, and made the escape key work while the keys are locked
metadata:
  type: project
---

Status: PLAN COMPLETE and CLOSED (2026-12-26). Sections 1 and 2 built and dev-tested (passed); Section 3 (docks) done: the two 2.7 changelog entries added, the Tab/Enter/Backspace lines removed from the readme, and todo items 1 and 2 moved to the finished section. Nothing outstanding. Scope (dev, 2026-12-26): todo items 1 and 2 only.

Changes made (2026-12-26, music.nvgt): Section 1 removed the Tab, Enter and Backspace fixed-folder shuffle handlers (and their shake sounds). Section 2 moved the escape handler above the applock gate, so while locked only Y (unlock) and Escape (exit menu) work and every other key stays disabled. Braces balance; the three folders stay reachable via Left/Right and G/R. These are the prerequisites for the forms work ([[project_forms_exploration_plan]]); item 3 (the forms rebuild) is separate. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

The two items:
1. Remove the pre-configured shuffling keys, tab, enter, backspace.
2. Make locking keys exclude the escape key.

## Proposed sections

### Section 1: remove the pre-configured shuffle keys (item 1)
- music.nvgt: delete the three handlers that jump to a fixed folder and shuffle a random track there: Tab (to "3dyw"), Enter (to "gc"), Backspace (to "stw"), including their shuffle feedback sounds. Those three folders (3dimensional your world, golden crayon, survive the wild) stay reachable the normal way, with Left/Right folder navigation and the G and R shuffles; only the fixed shortcuts go. This frees Tab, Enter and Backspace, which forms need (move focus, activate, edit). Nothing else depends on these handlers; "3dyw" stays the default start folder in dec.nvgt regardless.

### Section 2: make escape work while the keys are locked (item 2)
- music.nvgt: move the escape handler above the applock gate (`if(applock==1) continue;`), the same way the Y handler already sits above it, so escape is read before the lock skip. Result while locked: Y still unlocks, Escape still works, and every other key stays disabled. This reverses the Section 3 behavior where escape was inert while locked (that was tested and passed; this is a deliberate change of mind, not a regression).

### Section 3 (docks, last): changelog, readme, todo
- Changelog: the 2.7 block is already open (no version bump), so add entries on top, in the dev's style, to be decided together: one for removing the fixed shuffle keys, one for escape working while locked ([[feedback_changelog_rules]]).
- readme (mpl/docks/readme.txt): remove the Tab, Enter and Backspace shuffle-key lines; decide whether to note that escape works while locked ([[project_controls]] stays in step).
- todo list: move items 1 and 2 from Unfinished to the top of the Finished section, changing the prefix to "**Finished. " ([[feedback_todo_list]]).

## Open decisions (resolve one at a time)
1. RESOLVED (dev, 2026-12-26): while locked, Escape behaves exactly as unlocked (opens the exit confirmation menu), with Y the only other working key; the lock just stops blocking Escape.
2. RESOLVED (dev, 2026-12-26): keep them as two separate sections, Section 1 and Section 2 each on its own go-ahead, then the docks section last. Not batched.

## Q&A log
- 2026-12-26. Q: which todo entries does this plan cover? A (dev): "1 and 2 only" (remove the pre-configured shuffle keys; make locking exclude escape). Item 3 (forms rebuild) stays in [[project_forms_exploration_plan]].
- 2026-12-26. Q: while locked, should Escape open the exit menu exactly as unlocked (Y the only other working key)? A (dev): agreed.
- 2026-12-26. Q: batch Sections 1 and 2, or keep them separate? A (dev): "I like 2 sections", so each on its own go-ahead; docks last. Plan is settled; the dev commits it before building.
