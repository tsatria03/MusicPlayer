---
name: project_overview
description: MusicPlayer is an accessible, audio-only music player written in legacy NVGT (AngelScript); src/ holds the code, mpl/ the runtime assets, launched by mpl/mpl.py against C:\nvgt; aidocks written 2026-12-25
metadata:
  type: project
---

MusicPlayer (the exe and bundle are named mpl, the title shown is "music player") is a small, self-voicing music player for screen-reader users, in the same family as the dev's NVGT games. There are no visuals: it speaks through speech.nvgt (NVGT's tts/screen-reader output) and plays everything through sound_pool, so every action gives spoken and sound feedback. Since the 2.8 forms rebuild it is a non-visual audio_form with tabs (Library, Playlist, Player, Actions, Controls, Effects, Preferences; the Actions tab and the Library-first order are new in 3.0, and the Playlist tab in 3.1, after the 2.8 rebuild's original five Player-first); it still launches straight into playback of a random artist, album and track, looping, with every live key preserved in the Player tab's keyboard area, and the frequently-used actions on the Actions tab as a "shortcuts" tree. From there the listener can step and shuffle through artists, albums and tracks, adjust volume, pan and pitch, seek, pause, set an A-to-B loop, turn on and tune a DSP effect, change preferences, lock the keys, and quit through a confirmation menu. The form is built in show_player() (menus/menu.nvgt); the live keys are read each frame by handle_player_keys() (globals/music.nvgt). See [[project_code_map]] and [[project_forms_build_plan]].

It is offline and single instance (a named mutex through the ported `instance` class; a second launch shows an alert and exits, see src/mpl.nvgt). The README calls it "a simple program made to demonstrate playing music with ease"; the readme dock explains the dev wrote it because general players like foobar2000 are awkward with a screen reader when adjusting speed and pitch.

Layout and the moving parts:
- Code only in src/ (entry src/mpl.nvgt, includes under src/includes/), see [[project_code_map]].
- Runtime assets in mpl/ (sounds/, docks/, lib/), read with cwd set to mpl/, see [[project_launcher_and_cwd]].
- The music library lives in mpl/sounds/app/music/artists/<artist>/albums/<album>/tracks/ and is gitignored and not shipped; user playlists live in mpl/data/app/playlists (shipped seeds), see [[project_sound_layout]].
- Version is build/version.txt (currently 3.1), mirrored into src/includes/version.nvgt at launch, see [[project_build_pipeline]] and [[feedback_commits_and_version]].
- Player-facing docs (changelog.txt, readme.txt, todo list.txt) live in mpl/docks/ and ship as plain text files. The app has NO in-app dock viewer, so they are read outside the app (in a text editor); editing them changes nothing to launch or view in the program and never needs a relaunch. Player-facing history is mpl/docks/changelog.txt, see [[project_version_history]] and [[feedback_changelog_rules]].

This project reuses the dev's StrideRush conventions and much of its ported engine code; StrideRush is the sibling to consult, see [[reference_striderush]]. The aidocks memory folder and this index were created on 2026-12-25 ([[feedback_memory_folder_layout]]).
