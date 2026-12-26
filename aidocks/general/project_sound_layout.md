---
name: project_sound_layout
description: Where sounds live under mpl/sounds (app/music/<album>/music*.ext is the user's gitignored library; main/ui and main/misc are the shipped UI and feedback sounds), the album-id scheme and the natural-number track sort
metadata:
  type: project
---

All sounds are under mpl/sounds and are read cwd-relative as "sounds/..." ([[project_launcher_and_cwd]]).

## The music library: sounds/app/music/<album>/

Each album is a folder named by a short id (3dyw, aac, awd, bk, dl, dl2..dl9, echos, gc, gc2..gc6, manamon, rc, rsg, sbyw, sbyw2..sbyw16, stw, and so on). Inside, tracks are files named music1, music2, ... with a playable extension (mostly .ogg, some .wav and .mp3; the player accepts any extension because it globs "music*"). The code never hard-codes a track count: it globs `find_files("sounds/app/music/<album>/music*")` and `find_directories("sounds/app/music/*")`, then sorts with `natural_number_sort` so music2 precedes music10 ([[project_code_map]], musicfuncts get_new_album/get_new_track).

This whole tree is the user's own music library. It is gitignored (.gitignore: `mpl/sounds/app/music/`) and is NOT shipped: the release bundles an empty sounds/app/music ([[project_build_pipeline]]). So the album ids and counts differ per machine; code must tolerate missing or empty folders (main() already guards the zero-length cases).

The three fixed shuffle keys reference album ids directly (Tab 3dyw, Enter gc, Backspace stw, [[project_controls]]); those ids must exist in a given library for those keys to do anything.

## Shipped UI and feedback sounds: sounds/main/

- sounds/main/ui/menu/: the menu sounds setupmenu() points at (click.ogg, enter.ogg, open.ogg; edge reuses click, close reuses enter, no wrap sound).
- sounds/main/misc/: the feedback one-shots played by `pool` (seekback/seekforward, next/prev, foldchange, shake1-2, pause/play, lock/unlock, exit, voluchange, panchange, pitchchange, toggleon/off, switchon/off, medalbutton1-3). These ship with the app.

Several of these were taken from other apps and games (Spotify skip sounds, an old iOS sounds folder, Survive the Wild timer sounds), per the changelog ([[project_version_history]]).
