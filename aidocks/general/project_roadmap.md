---
name: project_roadmap
description: Post-2.8 direction, the A-to-B loop is the next feature taken on its own, and the remaining Preferences-style settings are batched for a settings-focused 2.9 (dev, 2026-12-27, tentative)
metadata:
  type: project
---

After 2.8 (the forms rebuild, now complete, [[project_forms_build_plan]]) the dev's intended direction as of 2026-12-27:
- The A-to-B loop is DONE and shipped in the 2.8 block (2026-12-27), [[project_ab_loop_plan]]. The dev added it to 2.8 rather than opening a new version, since the changelog block still had room. So 2.9 is now purely the settings batch below.
- The remaining setting-style todo items are batched for 2.9, making it a settings-focused release that fills out the Preferences categories deferred from 2.8: a Playback category (seek amount, start on the last track vs random, track-end choice), a Feedback category (the adjustment/playback/shuffle sound toggles), the quit fade style toggle (volume fade vs pitch wind-down, the StrideRush "global volume fading" port; Audio), the adjustment timer on/off and its speed (General, dev decided 2026-12-28, no new Adjustments category), remember volume/pan/pitch between sessions (General, cross-cutting), and the spoken-readouts on/off toggle (Speech). Category mapping finalized 2026-12-28; see also the rename note below. All of these are deferred, to build later.
- 2.9 is now OPEN. Built so far:
  - Feedback category (built and passed, dev confirmed 2026-12-28): three checkboxes (Adjustment / Playback / Shuffle sounds) placed after Audio, Option 1 of the grouping (mirrors the B/X/backslash keys; seek and skip stay under Playback, not split out), two-way synced with the keys and persisted on Save.
  - Playback category, seek amount only (built and passed 2026-12-28): a nine-value list (1-90 s) placed after Feedback, two-way synced with the Shift+number keys and persisted on Save. The dev chose to build just the seek amount for now. Still to add in this category, now tracked as two separate todo entries: (1) start on the last played track vs a random one; (2) track-end behavior (Repeat/Next/Random, which needs the track to stop looping and the loop to detect the end). The rest of the batch above is also still to build.
  - Renamed the "wait timer" to the "adjustment timer" (built and passed, dev confirmed 2026-12-28): the U/M spoken phrases, the readme and the todo, plus the internal variables (effectstime→adjusttime, effectstimer→adjusttimer; the on/off flag timeadjust was kept at the dev's request). A changelog entry logs it.
  - Preferences category order as of 2026-12-28: General, Audio, Feedback, Playback, Speech, Window.

Still tentative (the dev said "I think I want to"); the exact 2.9 scope is not locked. The deferred-settings background, and which Preferences categories 2.8 shipped versus deferred, is in [[project_forms_build_plan]] (the Section 5 scope decision and its "Deferred to later" list). On 2026-12-27 the dev completed the 2.9 settings backlog on the todo list: added the Feedback category line, the spoken-readouts toggle and the wait-timer on/off toggle, then collapsed the three granular Playback items (seek amount, start-on-last, track-end) into a single Playback settings category line to match the Feedback one. So the whole-category todo items (Feedback, Playback) each stand for several settings to build when reached.
