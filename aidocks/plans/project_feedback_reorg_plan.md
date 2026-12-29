---
name: project_feedback_reorg_plan
description: Plan to dissolve the Preferences Feedback category, folding adjustment sounds into General and playback sounds into Playback, and merging the shuffle sound into the playback group (removing the backslash key); five code sections plus docks, designed with the dev 2026-12-29
metadata:
  type: project
---

Status: COMPLETE (2026-12-29). All six sections built and passed: 1 merge the shuffle sound into the X-key playback group, 2 remove the backslash key, 3 Enable adjustment sounds in General, 4 Enable playback sounds in Playback, 5 remove the Feedback category, 6 docks and memory. Built in the open 3.0 block as two changelog entries (the shuffle merge plus backslash removal, and the category reorg). One commit per section, each committed by the dev before the next ([[feedback_plan_commit_cadence]]).

## Goal
The dev's fix for the awkward Feedback category: shuffle is really a playback sound, and a whole category for three checkboxes is heavy. So dissolve the Feedback category and relocate its contents:
- Adjustment sounds (`volsound`/`pansound`/`pitchsound`, the B key) become an "Enable adjustment sounds" checkbox in General, after the Startup tab list.
- Playback sounds (`pausefeedback`/`resumefeedback`/`seekfeedback`/`skipfeedback`, the X key) become an "Enable playback sounds" checkbox in Playback.
- Shuffle sound (`shufflefeedback`, the backslash key) merges into the playback group, and the backslash key is removed.
- The top-level Feedback category is removed. Preferences categories become General, Audio, Playback, Speech, Window.

The B and X keys stay. Only the backslash key goes. All the flags are already persisted in readpreffs/writepreffs, so persistence does not change; only the UI location and the shuffle grouping change.

## Shuffle merge (decided with the dev 2026-12-29)
`shufflefeedback` stays as the flag that gates the shuffle blip in the act_shuffle_* helpers, but it now moves together with the four playback flags: the X key and the new Playback checkbox toggle all five as one group, and backslash no longer touches it. The alternative, deleting `shufflefeedback` and gating shuffle on a playback flag, was considered and rejected as more invasive for no user-visible gain. The section order below was also confirmed by the dev.

## Section order (reordered from the dev's 1-5 list so the app stays coherent after every commit)
The dev listed five changes; built in this order so no sound group is ever left with neither a key nor a checkbox, and the Feedback category is only removed once its contents have new homes:
- Section 1 (code): merge shuffle into the playback group. The X-key handler (handle_player_keys, music.nvgt) toggles `shufflefeedback` along with pause/resume/seek/skip, and its on/off test includes `shufflefeedback`. (Dev point 1.)
- Section 2 (code): remove the backslash key handler in music.nvgt (it only toggled `shufflefeedback`, now covered by X). (Dev point 2.)
- Section 3 (code): add "Enable adjustment sounds" in General (menu.nvgt), after the Startup tab list, two-way synced with the B key (representative `volsound`), persisted via the existing flags. (Dev point 4.)
- Section 4 (code): add "Enable playback sounds" in Playback (menu.nvgt), after the seek list, two-way synced with the X key (representative `pausefeedback`, the whole five-flag group), persisted. (Dev point 5.)
- Section 5 (code): remove the Feedback category node and its three checkboxes and their loop sync from menu.nvgt, now that General and Playback hold the replacements. Preferences order becomes General, Audio, Playback, Speech, Window. (Dev point 3.)
- Section 6 (docks + memory): the changelog (likely multiple entries, see below), the readme (General and Playback gain a sounds checkbox; the Feedback category section goes; the backslash key leaves the key list), the todo if relevant, and the memory refresh ([[project_feature_map]], [[project_controls]], [[project_globals_flags]], [[project_version_history]], [[feedback_form_control_order]] is already satisfied since checkboxes sit after lists).

## Changelog (likely several entries, dev noted)
Candidate entries, player-facing, newest on top when written:
- Made it so the shuffle sound now turns on and off with the playback sounds, and removed the backslash key that used to toggle it on its own.
- Made it so the adjustment, playback and shuffle sound switches moved out of the old Feedback category: adjustment sounds is now in General, and playback sounds (now including the shuffle sound) is in Playback. The Feedback category is gone.
Exact wording and count settled in Section 6 with the dev; 3.0 is a major block capping at 20 entries ([[feedback_changelog_rules]]).

## Code touch points
- globals/music.nvgt: the KEY_X handler (add `shufflefeedback` to the group and its test); remove the KEY_BACKSLASH handler. The act_shuffle_* helpers in musicfuncts.nvgt still read `shufflefeedback` unchanged.
- menus/menu.nvgt: add the General and Playback checkboxes and their two-way syncs (mirroring the current Feedback checkbox sync pattern with set_checkbox_mark/change-detection shadows); remove the Feedback node, its three checkboxes, and their sync block.
- No savefuncts change: the flags are already read/written.

## Notes
- Two-way sync pattern to reuse: the current Feedback checkboxes in menu.nvgt use change-detection shadows (last_adj/last_play/last_shuf) with set_checkbox_mark, so a key and a checkbox never fight. The General and Playback checkboxes reuse that, dropping the separate shuffle shadow (shuffle folds into the playback group).
- Control order ([[feedback_form_control_order]]): checkboxes sit after lists, so the General adjustment checkbox follows the Startup tab list, and the Playback checkbox follows the seek list.
