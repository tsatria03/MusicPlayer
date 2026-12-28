---
name: project_roadmap
description: Post-2.8 direction, the A-to-B loop is the next feature taken on its own, and the remaining Preferences-style settings are batched for a settings-focused 2.9 (dev, 2026-12-27, tentative)
metadata:
  type: project
---

After 2.8 (the forms rebuild, now complete, [[project_forms_build_plan]]) the dev's intended direction as of 2026-12-27:
- The A-to-B loop is DONE and shipped in the 2.8 block (2026-12-27), [[project_ab_loop_plan]]. The dev added it to 2.8 rather than opening a new version, since the changelog block still had room. So 2.9 is now purely the settings batch below.
- The remaining setting-style todo items are batched for 2.9, making it a settings-focused release that fills out the Preferences categories deferred from 2.8: a Playback category (seek amount, start on the last track vs random, track-end choice), a Feedback category (the adjustment/playback/shuffle sound toggles), smooth volume and pitch fading (Audio), the adjustment wait-timer on/off and its hold-key speed (General), remember volume/pan/pitch and sound settings between sessions (General, cross-cutting), and the spoken-readouts on/off toggle (Speech).
- 2.9 is now OPEN. First entry built and passed (dev confirmed 2026-12-28): the Feedback category, three checkboxes (Adjustment / Playback / Shuffle sounds) placed after Audio, Option 1 of the grouping (mirrors the B/X/backslash keys; seek and skip stay under Playback, not split out), two-way synced with the keys and persisted on Save. The rest of the batch above is still to build.

Still tentative (the dev said "I think I want to"); the exact 2.9 scope is not locked. The deferred-settings background, and which Preferences categories 2.8 shipped versus deferred, is in [[project_forms_build_plan]] (the Section 5 scope decision and its "Deferred to later" list). On 2026-12-27 the dev completed the 2.9 settings backlog on the todo list: added the Feedback category line, the spoken-readouts toggle and the wait-timer on/off toggle, then collapsed the three granular Playback items (seek amount, start-on-last, track-end) into a single Playback settings category line to match the Feedback one. So the whole-category todo items (Feedback, Playback) each stand for several settings to build when reached.
