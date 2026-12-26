---
name: feedback_docks_section_last
description: in a multi-section build, the docks section (changelog, readme, todo list) is always the last section; code and refactor sections come first
metadata:
  type: feedback
---

When a build is split into sections, the docks section is always the last one. All code and refactor sections come before it.

**Why:** the dev (2026-12-25): "Recall that the docks section is always the last section." Player-facing documentation records what actually shipped, so it is written after the code is settled, not alongside it. This matches the sibling project's rule that changelog entries wait for the docks section ([[reference_striderush]], [[feedback_changelog_rules]]).

**How to apply:** when laying out a multi-section plan, put every code and refactor section first and the docks section (changelog entries, readme and game-document updates, todo list changes) last. Decide the changelog entries and todo updates with the dev in that final section ([[feedback_changelog_rules]], [[feedback_todo_list]]); code sections touch no docks.
