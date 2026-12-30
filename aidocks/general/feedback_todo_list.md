---
name: feedback_todo_list
description: mpl/docks/todo list.txt is a player-facing todo dock (added 2026-12-25, modeled on StrideRush's); player-facing entries only, an unfinished (####) and a finished (##) section, the exact empty-placeholder line kept when the unfinished section is empty; the unfinished section is ordered by priority with the TOP highest (dev, 2026-12-26), the finished section newest first; no version numbers
metadata:
  type: feedback
---

mpl/docks/todo list.txt is a player-facing document, added by the dev on 2026-12-25 and modeled on StrideRush's todo list ([[reference_striderush]]). It ships with the app alongside the readme, changelog and credits.

**Why:** the dev keeps a player-facing todo in their NVGT projects so players can see what is coming and what has shipped. It is not Claude's task tracker: developer and internal tasks go in aidocks/plans/, never here ([[feedback_memory_folder_layout]]).

Structure (two sections):
- Unfinished, under a #### heading ("...things that need to be finished for future versions of the app.").
- Finished, under a ## heading ("...things that are already finished from earlier versions of the app.").

Rules carried over from StrideRush:
- Player-facing only. No internal or plumbing tasks.
- No version numbers anywhere in the file, the same rule as the readme and changelog ([[feedback_changelog_rules]]).
- Empty placeholder: when the unfinished section has no items, it keeps this exact line, with a blank line on each side, under the #### heading:

Nothing is waiting here right now. New bugs, planned changes and anything still to be decided will be listed here as they come up.

Remove the placeholder when a real unfinished item is added, and put it back whenever the section empties again. The current file carries the same placeholder in the finished section too, since no todo items have shipped yet.
- Item prefixes (dev, updated 2026-12-30): unfinished items are each prefixed with four asterisks and a colon, "****Unfinished: ", and finished items with two asterisks and a colon, "**Finished: ". Both prefixes use a colon, not a period. (History: the 2026-12-26 entries went colon, then period; on 2026-12-30 the dev set both prefixes to colons and had the existing finished entries converted from "**Finished. " to "**Finished: ". So follow the colon form now.)
- Ordering of the unfinished section (dev, 2026-12-26): ordered by PRIORITY, with the TOP of the list the highest priority / what to tackle next, NOT newest-on-top. (The dev briefly tried bottom-highest earlier the same day, then reversed it to top-highest.) So the forms prerequisites sit at the top: "Remove the pre-configured shuffling keys" is first, then "Make locking keys exclude the escape key", then the forms rebuild. The finished section stays newest first. When an unfinished item is completed, move it to the top of the finished section and change its prefix from "****Unfinished: " to "**Finished: ".

**How to apply:** only touch this file when the dev says the docks are due ([[feedback_docks_later]]-style timing), not as part of code work. Write each entry as a whole player-facing sentence (as the changelog does), with the right prefix and no version numbers. In the unfinished section, place by priority: the top is the highest priority, so a high-priority item goes at the top; if an item's priority is unclear, ask the dev or add it near the bottom (lower priority) rather than assume.
