---
name: project_sound_layout
description: Where sounds live under mpl/sounds (app/music/artists/<artist>/<album>/music*.ext is the user's gitignored library, artist/album/track under an artists/ container, flattened to source-named artists with partN albums 2026-12-30, with a playlists/ container beside it and both containers shipped empty; main/ui/menu plus main/misc/{audio,control,global} are the shipped UI and feedback sounds, reorganized and renamed to .ogg 2026-12-26); the code plays the three-level library (artist support shipped in 2.7) and the misc feedback paths use the new layout
metadata:
  type: project
---

All sounds are under mpl/sounds and are read cwd-relative as "sounds/..." ([[project_launcher_and_cwd]]).

## The music library: sounds/app/music/artists/<artist>/<album>/<track> (plus a playlists/ container beside artists/)

Three levels under an artists/ container: sounds/app/music/artists/<artist>/<album>/<track>. The artists/ folder was added 2026-12-26; before that the three levels sat directly under music/, and before that (pre-2.7) the library was flat <album>/. As of 2026-12-30 the dev flattened the buckets: the old grouping folders (default, default2, favorite, favorite2) are gone, and artists/ now holds twelve source-named artist folders (3dyw, aac, awd, bk, dl, echos, gc, manamon, rc, rsg, sbyw, stw), each with one or more album folders named part1, part2, ... (dl has 9, gc 6, sbyw 16, the rest mostly one). Each album folder holds tracks named music1, music2, ... with a playable extension (mostly .ogg, some .wav and .mp3); the music* naming is a requirement of the glob, and loosening it is a 3.1 todo ([[project_roadmap]]). The code reads all three levels (artist support, shipped in 2.7, [[project_artist_support_plan]]): globals/music.nvgt startup and the get_new_artist/get_new_album/get_new_track plus change_artist/change_album helpers in functions/musicfuncts.nvgt glob find_directories("sounds/app/music/artists/*"), then .../artists/<artist>/*, then .../artists/<artist>/<album>/music*.

This whole tree is the user's own music library. It is gitignored (.gitignore ignores `mpl/sounds/app/music/artists/` and `mpl/sounds/app/music/playlists/`) and is NOT shipped. Beside artists/ sits a second container, sounds/app/music/playlists/, for the planned playlist feature (a 3.1 todo, [[project_roadmap]]); it currently holds placeholder folders (default, favorite) and nothing is built against it yet. The release ships both artists/ and playlists/ as EMPTY containers: build/tools.py's skip_music drops their contents during the copytree, and a makedirs guarantees the two folders exist even when built from a source with no library (MUSIC_CONTAINERS, [[project_build_pipeline]]). Artist names, album ids and track counts differ per machine; code must tolerate missing or empty folders.

## Shipped UI and feedback sounds: sounds/main/

Reorganized and renamed on 2026-12-26, all now .ogg (some were .wav). The code's feedback-sound paths were repointed to this layout in Section 1a of [[project_artist_support_plan]] (controls.nvgt, music.nvgt, menu.nvgt; tested and passing 2026-12-26, awaiting the dev's end-of-section commit), so the old flat misc names (voluchange.wav, panchange.wav, pitchchange.ogg, prev.wav, next.wav, foldchange.wav, seekback/seekforward.wav, pause/play.wav, lock/unlock.wav, exit.wav, shake1-2.wav) are gone from the code. The music-library paths (sounds/app/music) are still flat, pending Section 1b. Current layout and the old-to-new mapping (dev-confirmed 2026-12-26):
- sounds/main/ui/menu/: the menu sounds setupmenu() uses (click.ogg, enter.ogg, open.ogg; edge reuses click, close reuses enter, no wrap sound). UNCHANGED.
- sounds/main/misc/audio/: parameter-adjust blips: volume.ogg (was voluchange), pan.ogg (panchange), pitch.ogg (pitchchange).
- sounds/main/misc/control/: play.ogg, pause.ogg, next.ogg, previous.ogg (was prev), choose.ogg (artist and album change, was foldchange), skip.ogg (Alt+Right / the fast-forward seek; renamed from seek.ogg 2026-12-27), rewind.ogg (Alt+Left seek back AND Alt+R restart; old code used seekback for both), shake1.ogg/shake2.ogg (shuffle), lock.ogg, unlock.ogg, exit.ogg.
- sounds/main/misc/global/: switchon.ogg/switchoff.ogg (X and B toggles), toggleon.ogg/toggleoff.ogg (were the U adjustment-timer toggle; unused since that toggle was removed 2026-12-28, files kept), medalbutton1.ogg/medalbutton2.ogg/medalbutton3.ogg (adjustment-timer speed change, Up/Down).

Several of these were taken from other apps and games (Spotify skip sounds, an old iOS sounds folder, Survive the Wild timer sounds), per the changelog ([[project_version_history]]).
