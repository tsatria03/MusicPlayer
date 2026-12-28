---
name: feedback_keep_readme_in_sync
description: When a change adds something player-facing (a key, tab, setting or effect), update mpl/docks/readme.txt to match, in the docks section, to keep it in sync (dev, 2026-12-27)
metadata:
  type: feedback
---

The dev wants mpl/docks/readme.txt kept in sync with the app. Whenever new things are added that a player would see, use or press, update the readme so it describes them too, where it applies (dev, 2026-12-27). Internal-only changes (refactors, renames, engine plumbing) do not need a readme change.

**Why:** the readme is the player's manual; a feature that is not in it is effectively undiscoverable. This broadens the older "keep the readme key list in step with any control change" note ([[project_controls]]) to the whole readme, not just the key list.

**How to apply:** make the readme update in the docks section of a build, not during the code sections, the same timing as the changelog and the todo list ([[feedback_docks_section_last]], [[feedback_changelog_rules]]). Put each new item in its matching place: a new live key in the keyboard-commands list, a new setting under its Preferences category, a new effect in the effect reference, a new tab as its own section. The readme's structure as of 2.8: a welcome, a tabs overview, one section per tab (Player, Library, Controls, Effects, Preferences), every Preferences category and setting spelled out, the full per-key keyboard-commands list, and an effect reference covering all eight effects and their sliders. The dev formats it with a blank line after each category and section header. Re-read the readme before editing it; the dev edits it directly (for example the separators), so your cached copy can be stale.
