---
name: project_build_pipeline
description: build/ holds the release tools (tools.py/.bat/.ini, site_updater.ps1, version.txt); tools.ini names the app MusicPlayer with password TrackPlayer; the release ships docks/lib/sounds/data loose with an empty music folder and without the user's settings.plr/session.plr; releases/, the music library and settings.plr/session.plr are gitignored
metadata:
  type: project
---

The release pipeline is in build/, adapted from the dev's shared game tools ([[reference_striderush]]). No test suite, no linter.

## Files

- build/version.txt: the single version source (currently 3.1). The launcher mirrors it into src/includes/version.nvgt ([[project_launcher_and_cwd]], [[feedback_commits_and_version]]).
- build/tools.ini: `[app]` section (the games use `[game]`, same keys): name = MusicPlayer, password = TrackPlayer, nvgt_file = mpl.nvgt. A `[site]` section points at the dev's GitHub Pages repo (misc/tsatria03.github.io) and the app's index.html path.
- build/tools.py (about 780 lines): the builder. Reads tools.ini for app config and ~/.game_tools/tools.ini for the shared tool paths (nvgt, sevenzip, gh). It compiles with `nvgt -c` from src/, then copies the asset folders docks, lib, sounds and data from mpl/ into the release (sounds skips the music library, data skips the user's settings.plr and session.plr via skip_user_state).
- build/tools.bat: runs tools.py with py -3.12.
- build/site_updater.ps1: a tiny script that rewrites the version and release tag in the site's index.html.

## What ships

MusicPlayer ships its assets loose, with no encrypted sound packs (unlike the games' .srf packs). The release is a portable Windows 7z named MusicPlayer_windows_portable_password_is_TrackPlayer.7z; there is no installer (no iscc). The lib folder carries the runtime DLLs (bass, bassmix, bass_fx, phonon, the screen-reader clients SAAPI64/nvdaControllerClient64/zdsrapi). Crucially the user's music library is NOT shipped: tools.py's skip_music ignore callback empties the one music container (MUSIC_CONTAINERS is just ["artists"] as of 3.1, since playlists moved out of sounds), and a makedirs guarantees an empty sounds/app/music/artists exists ([[project_sound_layout]]). The data folder ships too (added 2026-12-28, after two releases went out without it), carrying the seeded effect presets under data/app/effects AND, as of 3.1, the seeded playlists under data/app/playlists (default and favorite); its copytree skips only the user's settings.plr and session.plr via a skip_user_state ignore callback, so the playlist seeds ride along.

## Gitignored

.gitignore excludes `New File*.txt` (stray empty scratch files), `lib/`, `releases/`, `user/`, the whole of `mpl/sounds/app/` (broadened in 3.1 from the old per-container music lines, so the user's music library stays local), and the user-state files `mpl/data/main/config/settings.plr` (saved preferences) and `mpl/data/main/config/session.plr` (saved session state), both untracked 2026-12-28. The seeded playlists under mpl/data/app/playlists are NOT ignored, so they are committed and shipped. So the committed repo is the code, the build tools, the docks, the seeded effect presets under mpl/data/app/effects, the seeded playlists under mpl/data/app/playlists, and the shipped UI/feedback sounds under mpl/sounds/main; the DLLs, the built releases, the music library, and the saved options and session stay local.

The dev runs tools.py, never Claude (dev, 2026-12-25). Claude edits; the dev builds. See [[feedback_dev_runs_and_builds]].
