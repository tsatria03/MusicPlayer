---
name: project_feature_map
description: What MusicPlayer does today, read from the code as of version 3.0 (the 2.8 forms rebuild and A-to-B loop, the 2.9 settings-and-session work, and the 3.0 Actions tab); the behavior, not the readme's wording
metadata:
  type: project
---

Compiled from the source, current to version 3.0. Key bindings and gating flags are in [[project_controls]]; value ranges and pitch math in [[project_audio_model]]; the form structure in [[project_code_map]] and [[project_forms_build_plan]]. Update this whenever a feature is added or changed ([[feedback_keep_readme_in_sync]]).

## Shape
Since 2.8 the app is a non-visual audio_form (screen reader plus keyboard, no visuals), built in show_player() (menus/menu.nvgt). A Category tab panel holds six tabs: Library, Player, Actions, Controls, Effects, Preferences (Library leads as of 3.0; the app still launches focused on the Player tab's keyboard area). Left/right switch tabs; Tab and Shift+Tab move between a tab's controls. The Player tab holds just the keyboard area carrying all the live keys below; a separate Actions tab (before Controls) holds the "shortcuts" action tree (previous, play/pause, next, rewind, restart, fast forward, the A B loop node, the reload-session and save-session leaves, then shuffle) whose leaves run the same act_* helpers the keys do (reload and save drive the manual session feature below). The Actions tab and the Library-first order are new in 3.0 (2026-12-29).

## Playback
- Launches by resuming the last saved session from session.plr (artist/album/track, volume/pan/pitch, the active effect's type and settings; the effect on/off is a separate Audio preference in settings.plr), looping (start_playback + readdata); a graceful fallback picks random for any part that no longer exists, and a first run with no session.plr is fully random. Saving the session is manual as of 2.9 (see App and session); the earlier write-on-change was removed ([[project_remember_state_plan]], new in 2.9).
- Pause/resume Space; restart Alt+R (and the "restart" tree leaf); seek back/forward Alt+Left/Right by SEEK_AMOUNT; speak position Alt+L. Shift plus the number row 1-9 sets SEEK_AMOUNT to 1/5/10/15/20/30/45/60/90 s (default 5 s), driving both the Alt arrows and the tree rewind/fast forward (new in 2.8). The same value is the Preferences Playback category's seek-amount list and is persisted on Save (2.9), so it survives a restart.
- A-to-B loop: dash sets A, equals sets B and starts looping, backspace speaks the range; Shift+dash/Shift+equals shrink/grow the end, Shift+backspace clears ([[project_ab_loop_plan]]). Clears on any track change.
- Window-focus behaviors (Preferences, Window category, all off by default): mute audio, mute speech, or pause the music while another window has the focus (globals/focus.nvgt).

## Library and navigation
- Artist/album/track ladder: plain Left/Right = artist, Shift = album, Control = track, each auto-plays ([[project_sound_layout]], [[project_artist_support_plan]]).
- Shuffle: G a random track, R a random album within the artist, O a random artist.
- The Library tab's "Music" tree browses the whole collection; Enter or Space on a track plays it.

## Volume, pan, pitch (keys plus the Controls tab sliders, two-way bound)
- Volume 0 to -50 dB: E/Q scroll by 1 (held, adjustment-timer throttled), W/S step by 5, L reset, V speak a label.
- Pan -50 to 50: D/A scroll by 1, C/Z step by 5, P reset, N speak a label.
- Pitch 25 to 400 percent, worked in semitones: I/K scroll by 0.1 semitone, J/F step by 1 semitone, T reset, H speak. The Controls tab's pitch slider reads in semitones (-24..+24).

## Effects (Effects tab)
- One DSP effect at a time: echo, reverb, lowpass, highpass, chorus, distortion, phaser, flanger; "none" turns it off. Alt+E is the master on/off (also the Audio "enable global audio effects" checkbox, two-way synced, 2.9), so a chosen type is audible only while effects are on. Applied to both the music and feedback pools ([[project_audio_model]], globals/effects.nvgt).
- Per-type presets, saved/loaded/renamed/deleted as plain key=value .mpf files, via a preset list and Save/Rename/Delete buttons ([[project_forms_build_plan]] Section 4c). The preset list opens on "custom" (first + focused, 2.9), which loads nothing, so switching types no longer reloads the default and a restored effect keeps its values. The active effect's type, slider values and selected preset name persist in session.plr; the on/off (effectsenabled) is a separate Audio preference in settings.plr ([[project_remember_state_plan]]).

## Preferences (Preferences tab: apply live, persisted by one Save settings button)
- General: ask to quit on escape (off makes escape quit straight away); pause the music when pressing escape (on by default; pauses the music while the exit prompt is open, off leaves it playing; only relevant while ask-to-quit is on); adjustment timer speed (2.9, a list of the ten 50-500 ms intervals, `adjusttime`, default 250, two-way synced with the Up/Down keys, persisted); startup tab (3.0, a list of all six tabs, `startuptab` stored by name, default Player, which sets which tab the app opens on, landing focused on that tab's main control); enable adjustment sounds (3.0 feedback reorg, the volsound/pansound/pitchsound toggle moved here from the removed Feedback category, two-way synced with the B key). Added 2026-12-28 (startup tab and adjustment sounds 2026-12-29).
- Audio: master output volume (separate from the music volume), output device, "enable global audio effects" (2.9, a checkbox mirror of the Alt+E `effectsenabled` toggle, two-way synced; persisted in settings.plr via the Save button like the other Audio settings), and "enable global volume fading" (2.9, flag `fademode`, default on): on fades the music out by volume on quit, off winds the pitch down (fade_volume_pool vs fade_pitch_pool, the StrideRush port).
- Playback (2.9): seek amount, a list of the nine 1-90 s jump sizes, two-way synced with the Shift+number keys (same SEEK_AMOUNT), persisted on Save; and enable playback sounds (3.0 feedback reorg, the pause/resume/seek/skip group plus the merged shuffle sound, two-way synced with the X key, moved here from the removed Feedback category). More Playback settings are planned.
- Speech (two sub-nodes since 3.0): General (configure and preview the text-to-speech voice) and Announcements (six toggles, all default off, one-way mirrors with no key sync, in the order volume/pitch/pan then artist/album/track). Announce volume/pitch/pan changes speak the new value while adjusting that parameter with the keys (`spokenvolume`/`spokenpitch`/`spokenpan`, separate from the always-on V/N/H readout keys); Announce artist/album/track changes speak the new name when moving through the arrow ladder (`spokenartist`/`spokenalbum`/`spokentrack`, artist on plain Left/Right, album on Shift, track on Control).
- Window: mute audio, mute speech, pause music, each when the window is unfocused.
The rest of the Playback category (start on last vs random track, track-end behavior) is still planned for later entries ([[project_roadmap]]).

## Feedback, announcements, timing
- Sound toggles: B adjustment sounds; X playback sounds (pause, resume, seek, skip, and since the 3.0 feedback reorg the shuffle sound too). The backslash key was removed in 3.0. These are the Preferences checkboxes "Enable adjustment sounds" (General) and "Enable playback sounds" (Playback), two-way synced with the keys; the old Feedback category was dissolved in 3.0 ([[project_feedback_reorg_plan]]).
- Speaking the value while adjusting is off by default and per-parameter (spokenvolume/spokenpan/spokenpitch, the Speech Announcements toggles, 3.0), and includes the unit for volume (decibels) and pitch (semitones), with pan spoken as the bare number; the V/N/H labelled readouts always work and no longer depend on those flags. Slash/Semicolon/Apostrophe speak the artist/track/album, each as a short label plus the name ("Music artist, "/"Music track, "/"Music album, "). Enter (and numpad Enter) speak a one-line summary, "Now playing" or "Paused" then track, album, artist (2.9).
- Adjustment timer (renamed from "wait timer" 2026-12-28; its on/off and U key removed 2026-12-28): always on, pacing the held scroll adjustments at `adjusttime` (default 250 ms). Up/Down change the speed by 50 ms (50-500), M speaks it ("adjustment timer, X ms"), and the General "Adjustment timer speed" list sets it too (two-way synced, persisted).

## App and session
- Offline, single instance (a second launch alerts and exits).
- Session save/reload is manual (2.9): Control+S or the "save session" tree leaf saves the current artist/album/track, volume/pan/pitch and active effect to session.plr (via act_save_session, "session saved"); Control+L or the "reload session" leaf re-reads session.plr and re-applies it, replaying the track through start_playback and re-syncing the Effects tab (restore_effect_ui, "session reloaded"). Both read once and split on Control so plain S/L are unaffected, and both sit below the applock gate, so the Y lock disables them ([[project_remember_state_plan]]).
- Settings save/reload is manual too (3.0): Shift+S or the Preferences "Save settings" button saves the Preferences to settings.plr (act_save_settings, "settings saved"); Shift+L or the "Reload settings" button (next to Save settings) re-reads settings.plr and resyncs every Preferences control to the last saved state (reloadsettings_requested, handled in the loop, "settings reloaded"), reverting unsaved changes. The output device, stored by name, falls back to the first device when the saved name is empty or missing so a reload can revert off a live device ([[project_settings_save_reload_plan]]).
- Keyboard lock Y; while locked only Y and Escape work.
- Exit: Escape opens a yes/no confirmation, or quits straight away when the ask-to-quit preference is off; on confirmed exit the music fades out.
- No in-app dock viewer: the changelog, readme and todo are text files read outside the app ([[project_overview]]).
