---
name: feedback_changelog_rules
description: mpl/docks/changelog.txt is the player-facing record; New in X. headers, newest block and newest entry on top, no version numbers inside entries, entries open Added / Made it so ... now / Fixed a bug where / Removed; bump build/version.txt with each new block
metadata:
  type: feedback
---

mpl/docks/changelog.txt is the source of truth for what shipped. It is a record for players, not a manual: plain player-facing prose, one idea per entry, newest block on top under a header, and newest entry on top within a block.

Header format (dev, 2026-12-26): the header is exactly "New in <major>.<minor>." with a capital N and a trailing period, for example "New in 2.7.". The blocks 1.0 through 2.6 had been written lowercase as "new in 2.6"; all 17 were corrected to the "New in X.Y." form on 2026-12-26. Write every new block's header that way.

Punctuation (dev, 2026-12-26): separate sentences with periods, never semicolons. The dev reworded a 2.7 entry that used a semicolon ("...survive the wild folders; you can still reach...") into two sentences ("...survive the wild folders. You can still reach..."). This applies to all docks text (changelog, readme, todo), not just the changelog.

**Why:** this is the dev's established changelog style, seen here through 1.0-2.6 and matching the sibling project ([[reference_striderush]]). Players read it, so engine internals, file names and how-to detail stay out.

How entries open (observed in this changelog and the sibling's rule):
- "Added ..." for something new.
- "Made it so ... now ..." for a change to existing behavior.
- "Fixed a bug where ..." for a fix, said from the player's side.
- "Removed ..." for something taken out.

No version numbers inside an entry; only the "New in X." header carries the number. The same goes for the readme and any todo list.

Entry cap (dev, 2026-12-26): a minor version's block holds at most 10 entries. When adding entries would push a block past 10, merge related entries into one rather than add an eleventh. The dev applied this when the 2.7 block reached 11: the separate O-shuffle and R-shuffle entries were merged into a single entry to stay at 10.

**How to apply:** each new block pairs with a bump of build/version.txt to the same number ([[feedback_commits_and_version]]). Keep dock lines reasonably short. This project uses minor versions 2.1, 2.2, ... and the sibling's numbering goes to the next major after x.9 (so 2.9 would be followed by 3.0, never 2.10). Confirm with the dev when the dev tags or releases. When unsure whether a change needs an entry, ask rather than add one.
