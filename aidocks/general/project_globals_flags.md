---
name: project_globals_flags
description: dec.nvgt's state model, the int-as-boolean feedback toggle flags (1 on, 0 off), the central applock gate that locks the keys, and the artist/album/track selection globals
metadata:
  type: project
---

dec.nvgt is the single declaration file (included early via the globals glob, [[project_code_map]]). It holds:
- The live audio values: `musicvolume`, `musicpan`, `musicpitch` (doubles), `musicslot`/`switchslot` (slot ints), `SEEK_AMOUNT` (the seek step, user-settable via Shift+1-9 and the Preferences Playback list, persisted on Save since 2.9) and `adjusttime` (the adjustment-timer speed in ms, 50-500, default 250). The feature was renamed from "wait timer" to "adjustment timer" 2026-12-28 (effectstime→`adjusttime`, effectstimer→`adjusttimer`), and the same day lost its on/off: the `timeadjust` flag and the U key were removed, so the timer is always on at `adjusttime`, set by Up/Down and the General list ([[project_audio_model]]).
- The current selection, artist/album/track ([[project_sound_layout]], [[project_artist_support_plan]]): `artisttype` (artist folder, default "default"), `albumtype` (album folder, default "3dyw"), `tracktype` (track file, default "music1"). These were renamed 2026-12-26 from musicartist/musictype/musictype2; the then-dead `playingMusictype` was removed at the same time. Startup overwrites all three by scanning the library, so the defaults only matter if a scan finds nothing.
- The pools (`musicpool`, `feedbackpool`, `spool`), `adjusttimer`, the shared menu `m`, and the `instance appstence("mpl")`.

## The toggle-flag pattern

Each feedback switch is an `int` used as a boolean, 1 for on and 0 for off (there is no bool here): `pausefeedback`, `resumefeedback`, `seekfeedback`, `skipfeedback`, `shufflefeedback`, `volsound`, `pansound`, `pitchsound`, `spokenvalues`, `spokenvolume`, `spokenpan`, `spokenpitch`. Each key handler checks its own flag before acting. (`timeadjust`, the adjustment-timer on/off, was removed 2026-12-28 when the timer lost its toggle.)

The control-sound flags also move in three key-toggled groups: adjustment (`volsound`/`pansound`/`pitchsound`, the B key), playback (`pausefeedback`/`resumefeedback`/`seekfeedback`/`skipfeedback`, the X key), and shuffle (`shufflefeedback`, the backslash key). Since 2.9 these same three groups are the Preferences Feedback category checkboxes (menus/menu.nvgt), two-way synced with the keys by change-detection (a group shares one representative flag; the checkbox and the key never fight) and persisted via readpreffs/writepreffs ([[project_forms_build_plan]], Feedback category). The group members always move together, so one representative per group is enough.

`askonquit` (added 2026-12-27, default 1) follows the same int-as-boolean pattern but is a user preference, not a key-handler toggle: 1 means escape shows the exit prompt, 0 means escape quits straight away (checked at the top of the escape block in music.nvgt). It is the first setting exposed on the Preferences tab (the General page checkbox) and the first one persisted via savedata through readpreffs/writepreffs ([[project_forms_build_plan]] 5a). `pauseonescape` (added 2026-12-28, default 1) is the second General checkbox, same pattern: 1 pauses the music while the exit prompt is open (the 2.8 behavior), 0 leaves it playing. It gates the pause in the escape block (music.nvgt) and persists the same way; it only matters while askonquit is 1, since that is when the prompt appears. `fademode` (added 2026-12-28, default 1) is the Audio category's "Enable global volume fading" checkbox: 1 fades the music out by volume on quit, 0 winds the pitch down (the StrideRush port, [[project_audio_model]]); persisted on Save. The adjustment-timer speed `adjusttime` (default 250) is the General "Adjustment timer speed" list, two-way synced with the Up/Down keys by change-detection and persisted on Save; the timer's old on/off (`timeadjust`) and U key were removed the same day, so there is no longer a toggle, just the speed.

`muteaudiounfocused`, `mutespeechunfocused`, `pausemusicunfocused` (added 2026-12-27, all default 0) are the Window-category preferences, same int-as-boolean pattern. They drive the focus behaviors in globals/focus.nvgt (mute the output, gate speak(), or pause the music while the window is unfocused) and are persisted the same way as askonquit ([[project_forms_build_plan]] 5b). (An earlier, larger flag set and the reverb state were removed in the cleanup; this is the live set.)

## The keyboard lock is a central gate

The keyboard lock (Y) is a single gate, not per-flag zeroing. The run loop in music.nvgt reads Y and Escape first, then `if(applock==1) continue;` skips every other handler for the rest of that frame while locked, so only unlock (Y) and the exit prompt (Escape) work. Y toggles `applock` (1 locked, 0 unlocked). Locking no longer touches the feedback flags, so the user's preferences are left intact ([[project_controls]]).

How to apply: adding a feedback control means declaring its gate flag in dec.nvgt and checking it in the handler. The lock is automatic through the central gate, so there is no Y block to keep in step, which used to be the easiest thing here to get wrong.
