---
name: project_version_history
description: MusicPlayer's version history lives in mpl/docks/changelog.txt (the player-facing source of truth), newest block on top, 1.0 through the current 2.8; this memory summarizes the arc and points at the changelog
metadata:
  type: project
---

The authoritative, player-facing history is mpl/docks/changelog.txt. Read it before changing an existing feature, to see what was decided. Do not duplicate every entry here; this memory is the map. The changelog format (New in X. headers, newest on top, the Added / Made it so ... now / Fixed a bug where / Removed openings, a version-bump per block) is covered in [[feedback_changelog_rules]].

Current version: 2.8 (build/version.txt), in progress. The 2.8 block holds the forms rebuild, the A-to-B loop and the docs updates (9 of the 10-entry cap used). 2.7 is closed at its 10 entries.

## The arc, oldest to newest

- 1.0-1.2: the foundation. Basic playback that looped one track, then continuous play, pause/resume (Enter at the time), volume and pitch via the FPS keys, the first value limits (pan +/-50, pitch bounds), and an early intro message later removed. A short-lived DTMF-tone feature was added then removed.
- 1.3-1.5: in-app shuffle without relaunching (first Space for one game, then Tab/Backspace and more), sound feedback for shuffles and the wait timer, folder navigation with Left/Right, the adjustable wait timer, the first keyboard lock with a passcode.
- 1.6-1.9: two full rewrites of the sound system, a menu-driven controls/shuffle UI with input fields and a settings (.ctn) folder, spoken feedback for all adjustable parameters, then R to shuffle across all folders. Lots of tracks added per game folder.
- 2.0: converted the whole app to NVGT (from BGT), with M1Maker's help porting sound_pool. Removed the menu system so the app launches straight into playback; escape made to quit instantly (later reverted). A newer DLL-backed sound system enabling delay/reverb/highpass was introduced.
- 2.1-2.5: pitch fade on pause/resume added then removed, the fade-out tape-stop on exit, natural-number sorting, Semicolon/Apostrophe readouts, actual-value (not percentage) spoken feedback, Ctrl/Shift track skipping, single-instance guard, empty-directory error checking, seek forward/back and track-position readout returning, pitch bounds tightened to 25-400 and moved to strict semitone steps.
- 2.6: escape now opens an exit confirmation menu instead of quitting instantly; pause moved to Space and golden-crayon shuffle moved to Enter; reverb toggle on Alt+E; pitch enforced to semitone values everywhere; the fade-timer adjustment removed; a pitch-after-pause bug fixed.
- 2.7 (current, closed): artist support, the headline change. The library was reorganized to artist/album/track ([[project_sound_layout]]) and the controls rebuilt around it: the arrow ladder (plain Left/Right = artist, Shift = album, Control = track), the G/R/O shuffle keys (track / album-within-artist / artist), and the Slash/Semicolon/Apostrophe readouts that each speak one name ([[project_controls]], [[project_artist_support_plan]]). Also: escape now works while the keys are locked; the pre-configured Tab/Enter/Backspace jump-to-folder keys and the reverb effect and its Alt+E toggle were removed; the sound effects were reorganized; and the lock-preferences and shuffle-repeat bugs were fixed. Closed at 10 entries ([[feedback_changelog_rules]]).
- 2.8 (current): the forms rebuild plus the A-to-B loop. The keyboard-only app was rebuilt as a non-visual audio_form with five tabs: Player (the live keys in a keyboard area, plus a "playing" action tree), Library (a browsable artist/album/track tree), Controls (volume/pitch/pan sliders with resets), Effects (one DSP effect at a time, echo through flanger, with saved .mpf presets and the Alt+E master toggle), and Preferences (General, Audio, Speech and Window categories that apply live and persist via a Save settings button). Escape now pauses the music while the exit menu is open. The A-to-B loop (dash sets A, equals sets B and loops, backspace clears, with shift to resize and read it) was added into the same block. One changelog entry per tab, built section by section ([[project_forms_build_plan]], [[project_ab_loop_plan]]).

## Notes for future history

Add each shipped change to changelog.txt, not here; update this summary only when the arc meaningfully shifts. Tags and GitHub releases: the sibling project does not record them in memory and the dev makes them; confirm this project's release/tag practice with the dev before assuming ([[feedback_commits_and_version]]).
