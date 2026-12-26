---
name: project_controls
description: The full MusicPlayer key map (plain keys, modifier combos, and the fixed shuffle-to-a-named-game keys), how each is gated by a toggle flag, and the keyboard lock
metadata:
  type: project
---

Every control is polled each frame in `musplay()` (globals/music.nvgt) with a 5 ms wait. Keys read as held use `key_repeating`/`key_down`; one-shots use `key_pressed`. Modifier state comes from `alt_is_down`/`control_is_down`/`shift_is_down` (extrafuncts.nvgt). The player-facing list is mpl/docks/readme.txt; keep that readme and this memory in step after any key change.

## Plain keys

- E / Q: volume up / down by 1 (held). W / S: volume up / down by 5. V: speak current volume with a label.
- D / A: pan right / left by 1 (held). C / Z: pan right / left by 5. N: speak current pan with a label.
- I / K: pitch up / down by 0.1 semitone (held). J / F: pitch up / down by 1 semitone. H: speak current pitch in semitones.
- L: reset volume. P: reset pan. T: reset pitch.
- Space: pause / resume.
- Left / Right (no modifier): previous / next album folder (plays that folder's first track).
- Up / Down: raise / lower the adjustment wait timer by 50 ms (only when the timer toggle is on).
- G: shuffle to a random track in the current folder. R: shuffle to a random track in a random folder.
- Semicolon: speak the focused folder. Apostrophe: speak the playing track and its folder.
- B: toggle adjustment sounds. X: toggle playback sounds. U: toggle the wait-timer feature. M: speak the timer value. Backslash: toggle shuffle sounds.
- Y: lock / unlock the keys (see below). Escape: open the exit confirmation menu ([[project_code_map]], menu.nvgt).

## Modifier combos

- Alt+Left / Alt+Right: seek back / forward by SEEK_AMOUNT (1000 ms).
- Alt+R: restart the track from 0. Alt+L: speak track position as "M:SS of M:SS". Alt+E: toggle the reverb effect ([[project_audio_model]]).
- Control or Shift + Left / Right: previous / next track within the current folder.

## Fixed shuffle-to-a-named-game keys

Tab, Enter, Backspace and R(with shuffle) jump to specific album folders by hard-coded id: Tab -> "3dyw", Enter -> "gc", Backspace -> "stw" (R picks a random folder). These folder ids are the music-library album names ([[project_sound_layout]]); the readme describes them to the player by game name ("3dimensional your world", "golden crayon", "survive the wild").

## Gating flags and the lock

Most keys are guarded by an int flag (for example `shufflekey`, `trimkey`, `resumekey`, `timekey`, `revkey`, `resetvolume`), 1 for on. These flags double as the keyboard lock ([[project_globals_flags]]): pressing Y sets `applock` and clears the flags so the keys go dead (and disables escape by clearing `exitapp`); pressing Y again restores them. So a new control should both read its own toggle flag and be cleared/restored in the Y lock block, or it will stay live while locked.
