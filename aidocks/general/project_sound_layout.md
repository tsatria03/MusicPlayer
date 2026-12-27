---
name: project_sound_layout
description: Where sounds live under mpl/sounds (app/music/<artist>/<album>/music*.ext is the user's gitignored library, reorganized to artist/album/track 2026-12-26; main/ui/menu plus main/misc/{audio,control,global} are the shipped UI and feedback sounds, reorganized and renamed to .ogg 2026-12-26); the misc feedback paths were repointed to the new layout in Section 1a; the code still reads the old flat music path until Section 1b
metadata:
  type: project
---

All sounds are under mpl/sounds and are read cwd-relative as "sounds/..." ([[project_launcher_and_cwd]]).

## The music library: sounds/app/music/<artist>/<album>/<track>

Reorganized to three levels on 2026-12-26 (was flat <album>/). The top folders are the artists, currently the organizational buckets default (holding albums 3dyw, gc, stw) and favorite (holding aac, awd, bk, dl, echos, manamon, rc, rsg, sbyw). Each album folder holds tracks named music1, music2, ... with a playable extension (mostly .ogg, some .wav and .mp3). The code is being updated to the three levels in [[project_artist_support_plan]]; until that lands it still globs the old flat path (find_directories("sounds/app/music/*") and find_files("sounds/app/music/<album>/music*") in musicfuncts), so playback does not work against the new layout yet.

This whole tree is the user's own music library. It is gitignored (.gitignore: `mpl/sounds/app/music/`) and is NOT shipped: the release bundles an empty sounds/app/music ([[project_build_pipeline]]). Artist names, album ids and track counts differ per machine; code must tolerate missing or empty folders.

## Shipped UI and feedback sounds: sounds/main/

Reorganized and renamed on 2026-12-26, all now .ogg (some were .wav). The code's feedback-sound paths were repointed to this layout in Section 1a of [[project_artist_support_plan]] (controls.nvgt, music.nvgt, menu.nvgt; tested and passing 2026-12-26, awaiting the dev's end-of-section commit), so the old flat misc names (voluchange.wav, panchange.wav, pitchchange.ogg, prev.wav, next.wav, foldchange.wav, seekback/seekforward.wav, pause/play.wav, lock/unlock.wav, exit.wav, shake1-2.wav) are gone from the code. The music-library paths (sounds/app/music) are still flat, pending Section 1b. Current layout and the old-to-new mapping (dev-confirmed 2026-12-26):
- sounds/main/ui/menu/: the menu sounds setupmenu() uses (click.ogg, enter.ogg, open.ogg; edge reuses click, close reuses enter, no wrap sound). UNCHANGED.
- sounds/main/misc/audio/: parameter-adjust blips: volume.ogg (was voluchange), pan.ogg (panchange), pitch.ogg (pitchchange).
- sounds/main/misc/control/: play.ogg, pause.ogg, next.ogg, previous.ogg (was prev), choose.ogg (artist and album change, was foldchange), seek.ogg (Alt+Right, seek forward), rewind.ogg (Alt+Left seek back AND Alt+R restart; old code used seekback for both), shake1.ogg/shake2.ogg (shuffle), lock.ogg, unlock.ogg, exit.ogg.
- sounds/main/misc/global/: switchon.ogg/switchoff.ogg (X and B toggles), toggleon.ogg/toggleoff.ogg (U timer toggle), medalbutton1.ogg/medalbutton2.ogg/medalbutton3.ogg (wait-timer adjust).

Several of these were taken from other apps and games (Spotify skip sounds, an old iOS sounds folder, Survive the Wild timer sounds), per the changelog ([[project_version_history]]).
