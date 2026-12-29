---
name: project_remember_state_plan
description: Plan for persisting live session state in session.plr (the sd savedata store), separate from settings.plr; resume artist/album/track, volume/pan/pitch and the active effect at launch, graceful fallback; shipped auto-save in 2.9, now being converted to manual save/reload (Control+S / Control+L); stores renamed from app.plr/options.plr 2026-12-28 (designed with the dev 2026-12-28)
metadata:
  type: project
---

Status: the auto-save feature is COMPLETE and shipped in 2.9 (2026-12-28). All four sections built and passed: Section 1 artist/album/track, Section 2 volume/pan/pitch, Section 3 the active effect (preset list reorder, persist/restore, and preset-name re-selection), Section 4 the docks (one combined changelog entry, the readme welcome line, this memory). FOLLOW-ON, NOT BUILT: the two stores were renamed app.plr -> session.plr and options.plr -> settings.plr (shipped, commit d3575b4, 2026-12-28), and the dev then decided session saving should be MANUAL instead of automatic; that conversion is planned in "Manual save/reload conversion" below. The two Playback settings that build on this (start-on-last, track-end) are still planned, not built. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Two savedata stores
- settings.plr (`st`, readpreffs/writepreffs in savefuncts.nvgt): the Preferences-tab settings. Written by the Save settings button.
- session.plr (`sd`, readdata/writedata in savefuncts.nvgt): the live session state. Both live under `savedir` (data/main/config) and are encrypted ([[project_code_map]], [[project_globals_flags]]).
- Rule (dev, 2026-12-28): any future persisted state that is NOT a Preferences-tab setting goes in session.plr, including the control and effect todo items (volume, pan, pitch, and every effect type's sliders plus the active type and on/off). settings.plr stays Preferences-only.

## Decisions (dev, 2026-12-28)
- Resume at launch (option B): start_playback() uses the saved selection, not a random one. The start-on-last-vs-random setting (a later todo item) will add the choice to force random.
- Write on each change: writedata() fires whenever the live state changes, not behind a manual Save (unlike settings.plr). Implemented as a change-detection in show_player's loop, one place that catches every path (keys, shuffle, Library pick). SUPERSEDED 2026-12-28 by the manual save/reload conversion below: the dev decided saving should be manual (a key and a tree leaf) like the Preferences Save button, so the change-detection is to be removed.
- Graceful fallback: keep each level that still exists and randomize that level and below when it does not (track gone, random track in the album; album gone, random album; artist gone or first run, full random). It falls out of a top-down existence-check cascade, no per-case logic.
- Effects scope: persist every effect type's six slider values, plus the active type and the on/off, not just the active effect.

## Mechanism
- readdata() (savefuncts.nvgt): sd.load(), then read each key into its global, guarded by sd.d.exists so a first run with no session.plr keeps the declared defaults. Called once in show_player() between readpreffs() and start_playback().
- writedata() (savefuncts.nvgt): sd.add each key, then sd.save(). Called from show_player's loop when the state changes.
- start_playback() (globals/music.nvgt): the graceful resume cascade, using string[] find() per level and file_exists() for the track.
- Change-detection: shadows last_artist/last_album/last_track are captured before start_playback resolves; the loop writes when the live globals differ, which also persists a launch-time fallback on the first frame (a clean resume changes nothing and writes nothing).

## Build sections (dev's scheme 2026-12-28, one commit per section, docks last, [[feedback_docks_section_last]])
- Section 1 (code): the artist/album/track foundation. DONE and PASSED (2026-12-28). savefuncts readdata/writedata for artist/album/track; menu.nvgt readdata call plus the shadows and the loop write; music.nvgt graceful start_playback.
- Section 2 (code): remember the player controls, volume/pan/pitch. DONE and PASSED (2026-12-28). savefuncts reads/writes musicvolume/musicpan/musicpitch (doubles); readdata (already called at startup) restores them before start_playback applies them, and the Controls sliders init from them; the loop change-detection extended to persist them on change.
- Section 3 (code): remember the ACTIVE effect only (dev chose active-only over per-type 2026-12-28, since named presets already cover curated per-effect setups). Two parts: (a) the preset-list reorder, "custom" first and focused so the sliders are never auto-reloaded (PASSED 2026-12-28); (b) persist/restore the active effect's type and settings (current_tag, current_fx) in session.plr, restoring the saved type with its slider values (parsed from current_fx) and applying it at launch (PASSED 2026-12-28); NOTE the effect on/off (effectsenabled) was first saved in session.plr here, then moved 2026-12-28 to settings.plr as the Audio "enable global audio effects" preference (saved by the Save button), when that checkbox was added, so session.plr no longer holds the on/off; (c) also persist the preset-list selection by name (current_preset) and re-select it at launch when it still exists, falling back to "custom" if it was deleted, so a cleanly loaded preset does not misleadingly come back as "custom" (dev, 2026-12-28; PASSED). Section 3 fully done and passed.
- Section 4 (docks plus memory): DONE (2026-12-28). One combined changelog entry covering the whole remember feature (and noting the preset-list-opens-on-custom change), the readme welcome line rewritten to resume-not-random, the readme Effects preset-list line updated to custom-first, the todo item moved to Finished, and this memory refresh.

## Manual save/reload conversion (planned 2026-12-28, not built)
The dev decided session saving should be manual, like the Preferences Save button, rather than the shipped write-on-change. Two keys plus two playing-tree leaves; launch still restores via readdata() as before, it just no longer captures a new session on its own. Speeches: "session saved" and "session reloaded".
- Prerequisite, already shipped (commit d3575b4): the stores were renamed app.plr -> session.plr and options.plr -> settings.plr in dec.nvgt, .gitignore and build/tools.py. Save/load is unchanged because it goes through the sd and st objects, not the filenames.
- Section 1 (code):
  - Remove the auto-save: delete the change-detection block in show_player's loop (the writedata() call) and the shadows that only feed it (last_artist/last_album/last_track and any volume/pan/pitch change-detection shadows).
  - Save: act_save_session() helper = writedata() + speak "session saved". A plain global helper (no UI), called by Control+S and the "save session" tree leaf.
  - Reload: readdata() then re-apply. Destroy the current playback and call start_playback() so the saved track returns through the graceful resume; volume/pan/pitch are applied by start_playback with the Controls sliders auto-following; the active effect is re-applied to the audio and the Effects tab is re-synced. Then speak "session reloaded".
  - Effects re-sync is the one tricky part: the Effects-tab control ids (efflist, es1-es6, presetlist) and the loop locals last_epos/last_preset_pos live inside show_player, so the launch-time effects-UI restore will be extracted into a shared helper that takes those ids plus last_epos/last_preset_pos by reference (int &out), called from both launch and reload. Reload is triggered by a global flag set by Control+L and the "reload" leaf, handled in the loop where the ids are in scope.
  - Key guards (read-a-key-once rule, [[project_nvgt_gotchas]]): S is volume-down-by-5, L is reset-volume, Alt+L is the position readout; read KEY_S and KEY_L once per frame and branch on control_is_down() so Control+S and Control+L do not disturb the plain keys.
  - Tree: two leaves after the A-to-B loop node, in the order reload then save session.
- Section 2 (docks plus memory): one changelog entry (Made it so ... now, manual save/reload), after checking the 2.9 ten-entry cap; the readme key list gains Control+S, Control+L and the two leaves, and any "saves automatically" wording becomes manual; memory refresh — finish the store rename across the other memories ([[project_controls]], [[project_globals_flags]], [[project_build_pipeline]], [[project_roadmap]]) and update this plan's status.

## Related todo items (all build on session.plr)
- Remember the playing artist/album/track: this foundation.
- Remember volume, pan and pitch: extend readdata/writedata with musicvolume/musicpan/musicpitch (doubles, savedata has read_double); same on-change write. (Its own todo item since the dev split it 2026-12-28.)
- Remember every audio effect's values: effectsenabled, the active effect type, and each of the eight types' six slider values. (Its own todo item, split from the above 2026-12-28.)
- Start on the last track vs a random one: a Preferences Playback setting (so it lives in settings.plr) that gates whether start_playback resumes or randomizes. The TRACK it resumes lives in session.plr; the SETTING lives in settings.plr, two files, two halves.
- What happens when a track ends: a separate Playback feature (stop looping, detect the end, act), not an session.plr concern.
