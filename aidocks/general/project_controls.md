---
name: project_controls
description: The full MusicPlayer key map (plain keys, the artist/album/track arrow ladder, the G/R/O shuffle keys, the Slash/Semicolon/Apostrophe readouts, and modifier combos), the per-key feedback flags, and the central applock lock
metadata:
  type: project
---

Every control is polled each frame in `handle_player_keys()` (globals/music.nvgt) with a 5 ms wait. Keys read as held use `key_repeating`/`key_down`; one-shots use `key_pressed`. Modifier state comes from `alt_is_down`/`control_is_down`/`shift_is_down` (extrafuncts.nvgt). The player-facing list is mpl/docks/readme.txt; keep that readme and this memory in step after any key change ([[feedback_changelog_rules]]).

The library is three levels, artist/album/track ([[project_sound_layout]], [[project_artist_support_plan]]); the current selection is held in `artisttype`/`albumtype`/`tracktype` ([[project_globals_flags]]). Every navigation and shuffle action auto-plays, and a move up a level resets the levels below to their first item (artist move -> first album, first track; album move -> first track).

## Plain keys

- E / Q: volume up / down by 1 (held). W / S: volume up / down by 5. V: speak current volume with a label.
- D / A: pan right / left by 1 (held). C / Z: pan right / left by 5. N: speak current pan with a label.
- I / K: pitch up / down by 0.1 semitone (held). J / F: pitch up / down by 1 semitone. H: speak current pitch in semitones.
- The adjust keys can also speak the new value as you change it: E/Q/W/S for volume, D/A/C/Z for pan, I/K/J/F for pitch, each gated by its own Speech category Announcements toggle (`spokenvolume`/`spokenpan`/`spokenpitch`, default off, 3.0). The V/N/H readouts always speak and no longer depend on these (the old shared `spokenvalues` was split three ways and unlinked from V/N/H in 3.0). Likewise the arrow ladder can speak the new name when changing artist (plain Left/Right), album (Shift+arrows) or track (Control+arrows), gated by `spokenartist`/`spokenalbum`/`spokentrack` (default off, 3.0); shuffle (O/R/G) stays silent, since it does not go through the prev/next helpers.
- L: reset volume. P: reset pan. T: reset pitch.
- Space: pause / resume.
- Left / Right (no modifier): previous / next artist (change_artist, lands on that artist's first album and first track).
- Up / Down: raise / lower the adjustment timer speed by 50 ms (50-500; always active since the on/off was removed 2026-12-28).
- G: shuffle to a random track in the current album (shuffle_current(3)). R: shuffle to a random album within the current artist, first track (change_album(3)). O: shuffle to a random artist, first album and first track (change_artist(3)). O is the only shuffle that crosses artists.
- Slash: speak the artist. Semicolon: speak the track (extension stripped). Apostrophe: speak the album. Each prepends a short label: "Music artist, "/"Music track, "/"Music album, " then the name (2026-12-28; was a bare name with no lead-in before). Enter (and numpad Enter): a one-line now-playing summary, lead-in "Now playing" while playing or "Paused" otherwise, then track (extension stripped), album, artist; read with key_repeating (re-announces while held), free in the keyboard area because the form excludes keyboard areas from its own Enter activation (form.nvgt), the two keys read with or per the read-a-key-once rule (2026-12-28).
- B: toggle adjustment sounds. X: toggle playback sounds, which since the 3.0 feedback reorg also includes the shuffle sound (merged in); the backslash key that used to toggle shuffle on its own was removed. M: speak the adjustment timer value ("adjustment timer, X ms"). (The adjustment timer's on/off and its U key were removed 2026-12-28; it is always on, and its speed is the General "Adjustment timer speed" list, 50-500 ms, two-way synced with Up/Down and persisted. The old name was "wait timer", renamed 2026-12-28.)
- Y: lock / unlock the keys (see below). Escape: open the exit confirmation menu, or quit straight away when the ask-to-quit preference is off. While the prompt is open the music pauses and resumes, unless the "pause on escape" General preference (`pauseonescape`, default 1) is off ([[project_code_map]], menu.nvgt).
- Dash / Equals / Backspace: the A-to-B loop. Dash sets loop point A, Equals sets B and starts looping, Backspace speaks the loop range. Each is read once per frame and then split by Shift (the read-a-key-once rule, [[project_nvgt_gotchas]]). State in dec.nvgt, helpers in musicfuncts.nvgt ([[project_ab_loop_plan]]).

## Modifier combos

- Alt+Left / Alt+Right: seek back / forward by SEEK_AMOUNT (a mutable global, default 5000 ms, set by the number row 1-9).
- Alt+R: restart the track from 0 (also the "restart" leaf in the playing tree). Alt+L: speak track position as "M:SS of M:SS".
- Shift+Left / Shift+Right: previous / next album within the current artist (change_album).
- Control+Left / Control+Right: previous / next track within the current album (shuffle_current).
- Alt+E: toggle the audio effects on or off (globals/effects.nvgt). Two-way synced with the Audio "enable global audio effects" checkbox since 2.9.
- Control+S: save the session (act_save_session in musicfuncts.nvgt: writedata, speaks "session saved"); also the playing-tree "save session" leaf. Control+L: reload the last saved session (sets `reload_requested`, the loop re-reads session.plr and re-applies it, speaks "session reloaded"); also the "reload session" leaf. Shift+S: save the Preferences settings (act_save_settings: writepreffs, "settings saved"; shared with the Preferences Save settings button). Shift+L: reload the settings (sets `reloadsettings_requested`, the loop re-reads settings.plr and resyncs every Preferences control to the last saved state, "settings reloaded"; shared with the Reload settings button). So S and L are each read once and split by modifier: Control = session, Shift = settings, plain = volume down by 5 / reset volume, and for L, Alt = position, the read-a-key-once rule ([[project_nvgt_gotchas]]). All sit below the applock gate, so the Y lock disables them (2.9 session, 3.0 settings; [[project_remember_state_plan]], [[project_settings_save_reload_plan]]).
- Shift+number row 1-9: set the seek amount (SEEK_AMOUNT, ms) to 1/5/10/15/20/30/45/60/90 seconds; speaks "seeking set to X". One-shot, guarded with shift_is_down() and !alt_is_down(). Does not require playback. The amount drives the Alt arrows and the tree rewind/fast forward (act_set_seek_amount in musicfuncts.nvgt). Plain digits and 0 are unbound. Since 2.9 the same SEEK_AMOUNT is also the Preferences Playback category's seek-amount list (two-way synced with these keys) and is persisted on Save ([[project_forms_build_plan]]).
- Shift+Dash / Shift+Equals: shorten / lengthen the A-to-B loop end by ABLOOP_STEP (a fixed 1000 ms, deliberately independent of the user-settable SEEK_AMOUNT so the seek amount never coarsens loop tuning). Shift+Backspace: clear the loop.

The three arrow blocks are mutually exclusive: each guards against the other modifiers (and Alt) so plain, Shift and Control never overlap. The shuffle keys mirror the ladder: O artist, R album, G track.

## Feedback flags and the lock

Each feedback sound is gated by its own int flag, 1 on / 0 off (`pausefeedback`, `resumefeedback`, `seekfeedback`, `skipfeedback`, `shufflefeedback`, `volsound`, `pansound`, `pitchsound`, and the `spoken*` readout toggles); a handler checks its flag before playing the blip ([[project_globals_flags]]). The keyboard lock is a central gate, not per-flag: the loop reads Y and Escape first, then `if(applock==1) continue;` skips every other handler while locked, so only unlock (Y) and the exit prompt (Escape) work. Adding a control therefore needs no Y-block wiring; the gate covers it automatically. (The old Tab/Enter/Backspace jump-to-folder keys were removed in 2.7; Backspace is now the A-to-B loop clear. Alt+E, once the removed reverb toggle, is now the effects on/off toggle.)
