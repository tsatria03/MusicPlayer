---
name: project_audio_model
description: The three sound_pools (musicpool, feedbackpool, spool), the mixer-per-pool DSP effects (set_fx via globals/effects.nvgt), the volume/pan/pitch value ranges (all plain linear values since 3.0, the pitch semitone model removed), and the fade-on-exit
metadata:
  type: project
---

All audio goes through sound_pool (deps/sound_pool.nvgt). Three pools are declared in dec.nvgt:
- musicpool: the one playing track. Its slot handle is `musicslot`; the track is played with `play_stationary(path, true)` (looping) and its live values set with `update_sound_start_values(musicslot, musicpan, musicvolume, musicpitch)`.
- feedbackpool: the feedback sounds (seek, skip, shuffle, pause/resume, toggles, lock). `switchslot` holds the last adjustment blip. (Renamed from `pool` on 2026-12-27.)
- spool: menu sounds, played by the exit menu's open sound.

## Pools and mixers

`initialize_sound_pools()` (decpool.nvgt) gives musicpool and feedbackpool each a `mixer()`; spool gets none, so menu sounds stay dry. The effects system (globals/effects.nvgt) sets the FX on those two mixers. initialize_sound_pools runs at startup in main(), which then calls `show_player()` (menus/menu.nvgt). The old `initialize_reverb_pools()` and the single `musplay()` loop are gone, replaced in the forms rebuild by show_player() plus start_playback()/handle_player_keys() ([[project_code_map]]).

## Effects

One DSP effect at a time runs on both the musicpool and feedbackpool mixers, driven by globals/effects.nvgt (Section 4 of the forms rebuild, [[project_forms_build_plan]]). `effectsenabled` (the Alt+E master toggle) plus `current_tag`/`current_fx` hold the state; `apply_music_fx()` is self-healing: for each of the eight fx tags it sets the active tag's fx string on both mixers when enabled, and clears every other tag, so switching type or turning effects off never leaves a stale effect. The eight types (echo/echo4, reverb/freeverb, lowpass, highpass, chorus, distortion, phaser, flanger) and their parameter defaults live in effects.nvgt and the Effects tab; per-type presets persist as plain .mpf files ([[project_forms_build_plan]] Section 4c). The old reverb_space.nvgt (a reverb_effect class and a per-frame revfxloop driving a freeverb string) was removed in 2.7; the Effects tab replaced it, and reverb is now just one of the eight types.

## Value ranges and math (controls.nvgt)

- Volume `musicvolume`: 0 (loudest) down to -100 decibels. 1 per scroll (E/Q), 5 per step (W/S), both clamped so a step can't overshoot. Reset (L) returns to 0.
- Pan `musicpan`: -100 to 100 balance. 1 per scroll (A/D), 5 per step (Z/C), clamped. Reset (P) returns to 0.
- Pitch `musicpitch`: a percentage, clamped 5 to 1000, adjusted and spoken as a plain number (the semitone model was removed in 3.0). Scroll (I/K) moves 1, step (J/F) moves 5, both clamped. Reset (T) returns to 100. Still stored as a double, so session.plr and update_sound_start_values are unchanged.
- `adjusttimer` plus `adjusttime` throttles the held scroll adjustments (default 250 ms; smaller is faster). Steps (W/S/J/F/Z/C) ignore the throttle. The speed is set by the Up/Down keys and the General "Adjustment timer speed" list (50-500 ms in 50 ms steps), two-way synced and persisted. (Renamed 2026-12-28 from effectstimer/effectstime. The on/off toggle, its U key and the `timeadjust` flag were all removed 2026-12-28; the timer is simply always on at the chosen speed, and the throttle reads `adjusttime` unconditionally.)
- `spokenvolume`/`spokenpan`/`spokenpitch` (each default 0, the Speech category Announcements toggles since 3.0) decide per parameter whether a scroll/step on that parameter speaks the new number (volume with "decibels", pan and pitch as the bare number); the V/N/H keys always speak the current value and, since 3.0, also just the raw number (volume with "decibels", pan and pitch bare) with no descriptive word. (The old single `spokenvalues` was removed in 3.0 and split three ways.)

## Fade on exit

On confirmed exit ([[project_controls]] escape menu), if music is playing it fades out before `exit()`; if nothing is playing it waits so the exit sound is heard. Since 2.9 the fade style follows the Audio preference `fademode`: 1 (default) fades by volume with `fade_volume_pool({@musicpool})`, 0 winds the pitch down with `fade_pitch_pool({@musicpool})` (both in deps/fade_pool.nvgt). The "Enable global volume fading" checkbox is the StrideRush port; it persists on Save.
