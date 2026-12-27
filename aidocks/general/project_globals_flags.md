---
name: project_globals_flags
description: dec.nvgt's state model, the int-as-boolean feedback toggle flags (1 on, 0 off), the central applock gate that locks the keys, and the artist/album/track selection globals
metadata:
  type: project
---

dec.nvgt is the single declaration file (included early via the globals glob, [[project_code_map]]). It holds:
- The live audio values: `musicvolume`, `musicpan`, `musicpitch` (doubles), `musicslot`/`switchslot` (slot ints), `SEEK_AMOUNT` (the seek step) and `effectstime` (the wait-timer interval, 500 or 250).
- The current selection, artist/album/track ([[project_sound_layout]], [[project_artist_support_plan]]): `artisttype` (artist folder, default "default"), `albumtype` (album folder, default "3dyw"), `tracktype` (track file, default "music1"). These were renamed 2026-12-26 from musicartist/musictype/musictype2; the then-dead `playingMusictype` was removed at the same time. Startup overwrites all three by scanning the library, so the defaults only matter if a scan finds nothing.
- The pools (`musicpool`, `feedbackpool`, `spool`), `effectstimer`, the shared menu `m`, and the `instance appstence("mpl")`.

## The toggle-flag pattern

Each feedback switch is an `int` used as a boolean, 1 for on and 0 for off (there is no bool here): `pausefeedback`, `resumefeedback`, `seekfeedback`, `skipfeedback`, `shufflefeedback`, `volsound`, `pansound`, `pitchsound`, `spokenvalues`, `spokenvolume`, `spokenpan`, `spokenpitch`, `timeadjust`. Each key handler checks its own flag before acting. (An earlier, larger flag set and the reverb state were removed in the cleanup; this is the live set.)

## The keyboard lock is a central gate

The keyboard lock (Y) is a single gate, not per-flag zeroing. The run loop in music.nvgt reads Y and Escape first, then `if(applock==1) continue;` skips every other handler for the rest of that frame while locked, so only unlock (Y) and the exit prompt (Escape) work. Y toggles `applock` (1 locked, 0 unlocked). Locking no longer touches the feedback flags, so the user's preferences are left intact ([[project_controls]]).

How to apply: adding a feedback control means declaring its gate flag in dec.nvgt and checking it in the handler. The lock is automatic through the central gate, so there is no Y block to keep in step, which used to be the easiest thing here to get wrong.
