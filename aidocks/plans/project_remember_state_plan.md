---
name: project_remember_state_plan
description: Plan for persisting live session state in app.plr (the sd savedata store), separate from options.plr; resume artist/album/track at launch now, and later volume/pan/pitch and every effect's settings; graceful fallback, write-on-change (designed with the dev 2026-12-28)
metadata:
  type: project
---

Status: COMPLETE (2026-12-28). All four sections built and passed: Section 1 artist/album/track, Section 2 volume/pan/pitch, Section 3 the active effect (preset list reorder, persist/restore, and preset-name re-selection), Section 4 the docks (one combined changelog entry, the readme welcome line, this memory). Shipped in the 2.9 block. The remaining app.plr items (volume/pan/pitch and every effect's settings) and the two Playback settings that build on this (start-on-last, track-end) are planned, not built. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Two savedata stores
- options.plr (`st`, readpreffs/writepreffs in savefuncts.nvgt): the Preferences-tab settings. Written by the Save settings button.
- app.plr (`sd`, readdata/writedata in savefuncts.nvgt): the live session state. Both live under `savedir` (data/main/config) and are encrypted ([[project_code_map]], [[project_globals_flags]]).
- Rule (dev, 2026-12-28): any future persisted state that is NOT a Preferences-tab setting goes in app.plr, including the control and effect todo items (volume, pan, pitch, and every effect type's sliders plus the active type and on/off). options.plr stays Preferences-only.

## Decisions (dev, 2026-12-28)
- Resume at launch (option B): start_playback() uses the saved selection, not a random one. The start-on-last-vs-random setting (a later todo item) will add the choice to force random.
- Write on each change: writedata() fires whenever the live state changes, not behind a manual Save (unlike options.plr). Implemented as a change-detection in show_player's loop, one place that catches every path (keys, shuffle, Library pick).
- Graceful fallback: keep each level that still exists and randomize that level and below when it does not (track gone, random track in the album; album gone, random album; artist gone or first run, full random). It falls out of a top-down existence-check cascade, no per-case logic.
- Effects scope: persist every effect type's six slider values, plus the active type and the on/off, not just the active effect.

## Mechanism
- readdata() (savefuncts.nvgt): sd.load(), then read each key into its global, guarded by sd.d.exists so a first run with no app.plr keeps the declared defaults. Called once in show_player() between readpreffs() and start_playback().
- writedata() (savefuncts.nvgt): sd.add each key, then sd.save(). Called from show_player's loop when the state changes.
- start_playback() (globals/music.nvgt): the graceful resume cascade, using string[] find() per level and file_exists() for the track.
- Change-detection: shadows last_artist/last_album/last_track are captured before start_playback resolves; the loop writes when the live globals differ, which also persists a launch-time fallback on the first frame (a clean resume changes nothing and writes nothing).

## Build sections (dev's scheme 2026-12-28, one commit per section, docks last, [[feedback_docks_section_last]])
- Section 1 (code): the artist/album/track foundation. DONE and PASSED (2026-12-28). savefuncts readdata/writedata for artist/album/track; menu.nvgt readdata call plus the shadows and the loop write; music.nvgt graceful start_playback.
- Section 2 (code): remember the player controls, volume/pan/pitch. DONE and PASSED (2026-12-28). savefuncts reads/writes musicvolume/musicpan/musicpitch (doubles); readdata (already called at startup) restores them before start_playback applies them, and the Controls sliders init from them; the loop change-detection extended to persist them on change.
- Section 3 (code): remember the ACTIVE effect only (dev chose active-only over per-type 2026-12-28, since named presets already cover curated per-effect setups). Two parts: (a) the preset-list reorder, "custom" first and focused so the sliders are never auto-reloaded (PASSED 2026-12-28); (b) persist/restore the active effect's type and settings (current_tag, current_fx) in app.plr, restoring the saved type with its slider values (parsed from current_fx) and applying it at launch (PASSED 2026-12-28); NOTE the effect on/off (effectsenabled) was first saved in app.plr here, then moved 2026-12-28 to options.plr as the Audio "enable global audio effects" preference (saved by the Save button), when that checkbox was added, so app.plr no longer holds the on/off; (c) also persist the preset-list selection by name (current_preset) and re-select it at launch when it still exists, falling back to "custom" if it was deleted, so a cleanly loaded preset does not misleadingly come back as "custom" (dev, 2026-12-28; PASSED). Section 3 fully done and passed.
- Section 4 (docks plus memory): DONE (2026-12-28). One combined changelog entry covering the whole remember feature (and noting the preset-list-opens-on-custom change), the readme welcome line rewritten to resume-not-random, the readme Effects preset-list line updated to custom-first, the todo item moved to Finished, and this memory refresh.

## Related todo items (all build on app.plr)
- Remember the playing artist/album/track: this foundation.
- Remember volume, pan and pitch: extend readdata/writedata with musicvolume/musicpan/musicpitch (doubles, savedata has read_double); same on-change write. (Its own todo item since the dev split it 2026-12-28.)
- Remember every audio effect's values: effectsenabled, the active effect type, and each of the eight types' six slider values. (Its own todo item, split from the above 2026-12-28.)
- Start on the last track vs a random one: a Preferences Playback setting (so it lives in options.plr) that gates whether start_playback resumes or randomizes. The TRACK it resumes lives in app.plr; the SETTING lives in options.plr, two files, two halves.
- What happens when a track ends: a separate Playback feature (stop looping, detect the end, act), not an app.plr concern.
