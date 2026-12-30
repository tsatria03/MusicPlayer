---
name: feedback_dock_line_length_1024
description: Keep every line in the player-facing docks (mpl/docks/) at or under 1024 characters
metadata:
  type: feedback
---

Keep every line in mpl/docks/ (readme.txt, changelog.txt, credits.txt, todo list.txt) at or under 1024 characters.

**Why:** the dev and players read the docks with a screen reader that splits longer lines mid-thought.

**How to apply:** break long paragraphs into shorter lines when writing or editing a dock file. This is one of the dev's cross-project conventions, adopted from StrideRush ([[reference_striderush]]); the docks here are well within it (longest line 893 as of 2026-12-30). Related: [[feedback_changelog_rules]].
