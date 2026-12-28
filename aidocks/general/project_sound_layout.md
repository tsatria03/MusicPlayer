---
name: project_sound_layout
description: Where sounds live under mpl/sounds (app/music/artists/<artist>/<album>/music*.ext is the user's gitignored library, artist/album/track under an artists/ container as of 2026-12-26; main/ui/menu plus main/misc/{audio,control,global} are the shipped UI and feedback sounds, reorganized and renamed to .ogg 2026-12-26); the code plays the three-level library (artist support shipped in 2.7) and the misc feedback paths use the new layout
metadata:
  type: project
---

All sounds are under mpl/sounds and are read cwd-relative as "sounds/..." ([[project_launcher_and_cwd]]).

## The music library: sounds/app/music/artists/<artist>/<album>/<track>

Three levels under an artists/ container. The artists/ folder was added 2026-12-26; before that the three levels sat directly under music/, and before that (pre-2.7) the library was flat <album>/. The artist folders are organizational buckets, currently default (albums 3dyw, gc, stw), default2, favorite (aac, awd, bk, dl, echos, manamon, rc, rsg, sbyw) and favorite2. Each album folder holds tracks named music1, music2, ... with a playable extension (mostly .ogg, some .wav and .mp3). The code reads all three levels (artist support, shipped in 2.7, [[project_artist_support_plan]]) and was repointed to the artists/ container on 2026-12-26, so playback works against this layout: globals/music.nvgt startup and the get_new_artist/get_new_album/get_new_track plus change_artist/change_album helpers in functions/musicfuncts.nvgt glob find_directories("sounds/app/music/artists/*"), then .../artists/<artist>/*, then .../artists/<artist>/<album>/music*.

This whole tree is the user's own music library. It is gitignored (.gitignore: `mpl/sounds/app/music/`) and is NOT shipped: the release bundles an empty sounds/app/music ([[project_build_pipeline]]). Artist names, album ids and track counts differ per machine; code must tolerate missing or empty folders.

## Shipped UI and feedback sounds: sounds/main/

Reorganized and renamed on 2026-12-26, all now .ogg (some were .wav). The code's feedback-sound paths were repointed to this layout in Section 1a of [[project_artist_support_plan]] (controls.nvgt, music.nvgt, menu.nvgt; tested and passing 2026-12-26, awaiting the dev's end-of-section commit), so the old flat misc names (voluchange.wav, panchange.wav, pitchchange.ogg, prev.wav, next.wav, foldchange.wav, seekback/seekforward.wav, pause/play.wav, lock/unlock.wav, exit.wav, shake1-2.wav) are gone from the code. The music-library paths (sounds/app/music) are still flat, pending Section 1b. Current layout and the old-to-new mapping (dev-confirmed 2026-12-26):
- sounds/main/ui/menu/: the menu sounds setupmenu() uses (click.ogg, enter.ogg, open.ogg; edge reuses click, close reuses enter, no wrap sound). UNCHANGED.
- sounds/main/misc/audio/: parameter-adjust blips: volume.ogg (was voluchange), pan.ogg (panchange), pitch.ogg (pitchchange).
- sounds/main/misc/control/: play.ogg, pause.ogg, next.ogg, previous.ogg (was prev), choose.ogg (artist and album change, was foldchange), skip.ogg (Alt+Right / the fast-forward seek; renamed from seek.ogg 2026-12-27), rewind.ogg (Alt+Left seek back AND Alt+R restart; old code used seekback for both), shake1.ogg/shake2.ogg (shuffle), lock.ogg, unlock.ogg, exit.ogg.
- sounds/main/misc/global/: switchon.ogg/switchoff.ogg (X and B toggles), toggleon.ogg/toggleoff.ogg (were the U adjustment-timer toggle; unused since that toggle was removed 2026-12-28, files kept), medalbutton1.ogg/medalbutton2.ogg/medalbutton3.ogg (adjustment-timer speed change, Up/Down).

Several of these were taken from other apps and games (Spotify skip sounds, an old iOS sounds folder, Survive the Wild timer sounds), per the changelog ([[project_version_history]]).
