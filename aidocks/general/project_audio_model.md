---
name: project_audio_model
description: The three sound_pools (musicpool, feedbackpool, spool), the mixer-per-pool reverb wiring (freeverb via set_fx), the volume/pan/pitch value ranges and the semitone pitch math, and the fade-on-exit
metadata:
  type: project
---

All audio goes through sound_pool (deps/sound_pool.nvgt). Three pools are declared in dec.nvgt:
- musicpool: the one playing track. Its slot handle is `musicslot`; the track is played with `play_stationary(path, true)` (looping) and its live values set with `update_sound_start_values(musicslot, musicpan, musicvolume, musicpitch)`.
- feedbackpool: the feedback sounds (seek, skip, shuffle, pause/resume, toggles, lock). `switchslot` holds the last adjustment blip. (Renamed from `pool` on 2026-12-27.)
- spool: menu sounds, played by the exit menu's open sound.

## Pools and mixers

`initialize_sound_pools()` (decpool.nvgt) gives musicpool and pool each a `mixer()`. spool gets none, so menu sounds stay dry. `initialize_reverb_pools()` (reverb_space.nvgt) also fills a module-global `pools = {musicpool, pool}` that the reverb loop drives. Both run at startup in main() before `musplay()`.

## Reverb

SUPERSEDED (reverb_space.nvgt was removed in 2.7; DSP effects now live in globals/effects.nvgt and the Effects tab, see [[project_forms_build_plan]] Section 4, with the master toggle on Alt+E): reverb_space.nvgt held a `reverb_effect` class (dry, wet, room size, damping, width, plus a random id token) and an array `reverb_effects`. `create_reverb_effect(...)` pushes one and sets every pool's mixer FX to a freeverb string `"$<id>:freeverb:<dry>:<wet>:<size>:<damp>:<width>"`. `destroy_all_reverb_effects()` sets the FX back to "$" (clear) and empties the array. `revfxloop()` runs every frame in the loop to keep the applied effect in sync. Alt+E toggles reverb on and off with default values from dec.nvgt (revdry/revwet 1.0, revsize/revdamp 0.5, revwidth 1.0; reverid is a random token).

## Value ranges and math (controls.nvgt)

- Volume `musicvolume`: 0 (loudest) down to -50 decibels. 1 per scroll (E/Q), 5 per step (W/S). Reset (L) returns to 0.
- Pan `musicpan`: -50 to 50 balance. 1 per scroll (A/D), 5 per step (Z/C). Reset (P) returns to 0.
- Pitch `musicpitch`: a percentage internally, clamped 25 to 400, but adjusted and spoken in semitones. Scroll (I/K) moves 0.1 semitone, step (J/F) moves 1 semitone, via `musicpitch * pow(2.0, n/12.0)`. Spoken value is `12 * log2(musicpitch/100)`. Reset (T) returns to 100 (0 semitones).
- `effectstimer` plus `effectstime` throttles the held scroll adjustments (default 500 ms; the U toggle drops it to 250 for faster adjustment). Steps (W/S/J/F/Z/C) ignore the throttle.
- `spokenvalues` (default 0) decides whether each scroll/step speaks the new number; the V/N/H keys always speak a labelled description of the current value.

## Fade on exit

On confirmed exit ([[project_controls]] escape menu), if music is playing it fades out with `fade_volume_pool({@musicpool})` (deps/fade_pool.nvgt) before `exit()`; if nothing is playing it waits so the exit sound is heard.
