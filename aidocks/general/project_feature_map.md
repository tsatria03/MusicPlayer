---
name: project_feature_map
description: What MusicPlayer does today, read from the code (music.nvgt, effects.nvgt, reverb_space.nvgt, menu.nvgt, extrafuncts.nvgt, musicfuncts.nvgt) as of version 2.6; the behavior, not the readme's wording
metadata:
  type: project
---

Compiled from the source on 2026-12-25 (version 2.6), not from the docks. The key bindings and the gating flags are detailed in [[project_controls]]; the value ranges and pitch math in [[project_audio_model]]. Update this when a feature is added or changed.

## Playback
- Starts playing on launch: a random album folder, a random track in it, looping ([[project_overview]]).
- Plays continuously regardless of window focus (no pause-on-focus-loss in the loop).
- Pause/resume: Space. Seek back/forward by 1 second (SEEK_AMOUNT 1000 ms): Alt+Left/Right. Restart the track: Alt+R. Speak position as M:SS of M:SS: Alt+L.

## Track and folder navigation
- Previous/next album folder: plain Left/Right (plays the new folder's first track).
- Previous/next track within the folder: Control or Shift + Left/Right.
- Shuffle a random track in the current folder: G. Shuffle a random track in a random folder: R.
- Jump to a fixed album: Tab -> 3dyw, Enter -> gc, Backspace -> stw ([[project_sound_layout]]).
- Natural-number sort of albums and tracks; tolerates empty or missing folders.

## Volume (0 to -50 dB)
- Fine by 1 (held): E up, Q down (wait-timer throttled). Step by 5: W up, S down. Reset to 0: L. Speak with a word label (very loud to very quiet): V.

## Pan (-50 to 50)
- Fine by 1 (held): D right, A left. Step by 5: C right, Z left. Reset to center: P. Speak with a direction label: N.

## Pitch (clamped 25 to 400, worked in semitones)
- Fine by 0.1 semitone (held): I up, K down. Step by 1 semitone: J up, F down. Reset to normal: T. Speak in semitones with a label: H.

## Effects and timing
- Reverb (freeverb) toggle: Alt+E, applied across the music and feedback pools, off by default ([[project_audio_model]]).
- Adjustment wait timer: U toggles (250 ms on, 500 ms otherwise); Up/Down change it by 50 ms; M speaks it. Paces the held fine adjustments.

## Spoken and sound feedback, with toggles
- Spoken numeric feedback while adjusting is off by default (the V/N/H labelled readouts always work).
- Adjustment sounds: B. Playback sounds (pause/resume/seek/skip): X. Shuffle sounds: Backslash.

## Announcements
- Focused folder: Semicolon. Playing track and its folder: Apostrophe (tracks the playing folder separately from the browsed one, so it stays correct while browsing).

## App and session
- Single instance only; a second launch alerts and exits ([[project_overview]]).
- Keyboard lock: Y locks/unlocks; while locked almost every key and Escape are disabled ([[project_globals_flags]]).
- Exit: Escape opens a yes/no confirmation; yes fades the music out and quits, no says "canceled" ([[project_code_map]]).
- The window title shows the version; every action gives screen-reader speech plus a sound.
