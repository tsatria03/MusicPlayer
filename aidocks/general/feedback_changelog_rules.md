---
name: feedback_changelog_rules
description: mpl/docks/changelog.txt is the player-facing record; New in X. headers, newest block and newest entry on top, no version numbers inside entries, entries open Added / Made it so ... now / Fixed a bug where / Removed; bump build/version.txt with each new block
metadata:
  type: feedback
---

mpl/docks/changelog.txt is the source of truth for what shipped. It is a record for players, not a manual: plain player-facing prose, one idea per entry, newest block on top under a header, and newest entry on top within a block.

Header format (dev, 2026-12-26): the header is exactly "New in <major>.<minor>." with a capital N and a trailing period, for example "New in 2.7.". The blocks 1.0 through 2.6 had been written lowercase as "new in 2.6"; all 17 were corrected to the "New in X.Y." form on 2026-12-26. Write every new block's header that way.

Ordering a batch of entries (dev, 2026-12-27): when several entries are added for one version at once, order them reverse chronological by when each feature was actually built, newest on top, not by tab order or any other logical grouping. In the 2.8 forms block Claude drafted them Player-first (oldest-first) and the dev had to reorder to Preferences, Effects, Controls, Library, Player (the reverse of the 1-to-5 build order), with the earlier escape-pause entry last because it was built first. So: last-built goes on top.

Punctuation (dev, 2026-12-26): separate sentences with periods, never semicolons. The dev reworded a 2.7 entry that used a semicolon ("...survive the wild folders; you can still reach...") into two sentences ("...survive the wild folders. You can still reach..."). This applies to all docks text (changelog, readme, todo), not just the changelog.

**Why:** this is the dev's established changelog style, seen here through 1.0-2.6 and matching the sibling project ([[reference_striderush]]). Players read it, so engine internals, file names and how-to detail stay out.

How entries open (observed in this changelog and the sibling's rule):
- "Added ..." for something new.
- "Made it so ... now ..." for a change to existing behavior.
- "Fixed a bug where ..." for a fix, said from the player's side.
- "Removed ..." for something taken out.

No version numbers inside an entry; only the "New in X." header carries the number. The same goes for the readme and any todo list.

Entry cap: a minor version's block holds at most 10 entries (dev, 2026-12-26); a major version's block (an x.0 such as 3.0) holds at most 20 (dev, 2026-12-29). When adding entries would push a block past its cap, merge related entries into one rather than go over. The dev applied the 10 cap when the 2.7 block reached 11: the separate O-shuffle and R-shuffle entries were merged into a single entry to stay at 10.

**How to apply:** each new block pairs with a bump of build/version.txt to the same number ([[feedback_commits_and_version]]). Keep dock lines reasonably short. This project uses minor versions 2.1, 2.2, ... and the sibling's numbering goes to the next major after x.9 (so 2.9 would be followed by 3.0, never 2.10). Confirm with the dev when the dev tags or releases. When unsure whether a change needs an entry, ask rather than add one.
