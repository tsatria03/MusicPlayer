---
name: project_globals_flags
description: dec.nvgt's state model, the int-as-boolean toggle flags (1 on, 0 off), how the Y lock flips them all, and the feature-vs-lock double duty that makes adding a control a two-place edit
metadata:
  type: project
---

dec.nvgt is the single declaration file (included early via the globals glob, [[project_code_map]]). It holds:
- The live audio values: `musicvolume`, `musicpan`, `musicpitch` (doubles), `musicslot`/`switchslot` (slot ints), and the reverb defaults ([[project_audio_model]]).
- The current selection: `musictype` (focused album folder, default "3dyw"), `musictype2` (current track file, default "music1"), `playingMusictype` (the folder the playing track belongs to, kept distinct so the Apostrophe readout stays correct while browsing).
- The pools, `effectstimer`, the shared menu `m`, the `instance appstence("mpl")`, and the reverb token.

## The toggle-flag pattern

Nearly every feature switch is an `int` used as a boolean, 1 for on and 0 for off (there is no bool here): `pausefeedback`, `resumefeedback`, `seekfeedback`, `skipfeedback`, `shufflefeedback`, `volsound`, `pansound`, `pitchsound`, `revkey`, `shufflekey`, `shufflesoundkey`, `playsoundkey`, `paramsoundkey`, `trimkey`, `speakmuskey`, `resumekey`, `timekey`, `timeadjust`, `volumeadjust`, `panadjust`, `pitchadjust`, `spokenvolume`, `spokenpan`, `spokenpitch`, `resetvolume`, `resetpan`, `resetpitch`, `spokenvalues`, `applock`, `exitapp`. Each key handler checks its own flag before acting.

## The Y lock reuses the same flags

The keyboard lock (Y) does not use a single gate: it sets `applock=1` and manually zeroes most of the feature flags (and `exitapp`), then on unlock sets them all back to 1. So the flags serve two jobs at once, the feature's own on/off and the global lock.

How to apply: when adding a control, add its gate flag to dec.nvgt, check it in the handler, AND add it to both halves of the Y block in music.nvgt, or the control will keep working while the keys are "locked". This two-place coupling is the easiest thing to get wrong here.
