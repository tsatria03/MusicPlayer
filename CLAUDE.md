# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repository.

It is a lean dispatcher: the orientation you need first, plus a trigger for every load-bearing rule. The detail lives in `aidocks/` (indexed in `aidocks/memory.md`): `aidocks/general/` for topics and conventions, `aidocks/plans/` for feature plans. These aren't auto-loaded, so treat every double-bracketed trigger as "there is a rule here; read it before you touch this." "Memory" always means `aidocks/`.

## What this is

MusicPlayer (the bundle and exe are named `mpl`; the window says "music player") is a small, accessible, audio-only music player for screen-reader users, written in NVGT (an AngelScript engine). No visuals: it speaks and plays everything through sound_pool. It launches straight into playback of a random track from a random album folder, loops it, and runs one key-polling loop that lets the listener shuffle albums and tracks, adjust volume, pan and pitch, seek, pause, toggle reverb, lock the keys, and quit through a confirmation menu. It is offline and single instance. See **[[project_overview]]**.

Current version is in `build/version.txt` (2.6). It is the single version source, mirrored into `src/includes/version.nvgt` at launch; never hand-edit version.nvgt ([[feedback_commits_and_version]]). Player-facing history is `mpl/docks/changelog.txt` ([[project_version_history]], [[feedback_changelog_rules]]).

This project reuses the dev's StrideRush conventions and much of its ported engine code. StrideRush is the sibling to consult for patterns and for the fuller NVGT rule set; it is read only ([[reference_striderush]]).

## Layout: code and assets are split

- `src/`: code only. Entry `src/mpl.nvgt`; `src/includes/includes.nvgt` glob-includes `main/deps`, `main/functions`, `main/globals`, `main/menus` (a glob reaches only files directly in its folder). See **[[project_code_map]]**.
- `mpl/`: the runtime assets the app reads (`sounds/`, `docks/`, `lib/`) plus the launcher `mpl.py`.
- `build/`: the release pipeline (`tools.py`, `tools.bat`, `tools.ini`, `site_updater.ps1`, `version.txt`). See **[[project_build_pipeline]]**.
- `releases/`, `lib/` and the music library `mpl/sounds/app/music/` are gitignored.
- `aidocks/`: this project's memory folder (committed).

The cwd trick: `mpl/mpl.py` runs `../src/mpl.nvgt` with cwd = `mpl/`, so cwd-relative paths in code (`sounds/...`, `docks/...`) resolve under `mpl/`, while `#include` paths resolve relative to `src/`. The engine is the legacy fork at `C:\nvgt` (BASS audio). See **[[project_launcher_and_cwd]]**.

## Running and building

No test suite, no linter. The dev runs and builds, never Claude: Claude edits the source and the dev relaunches `mpl.py` (and runs `build/tools.py` to build). Don't launch or build yourself ([[feedback_dev_runs_and_builds]], [[project_launcher_and_cwd]], [[project_build_pipeline]]). A failed launch writes compile errors to `mpl/errors.txt`.

## Memory dispatch: where the detail lives

| Topic | Open before you... |
|---|---|
| **[[project_version_history]]** | change an existing feature (read `mpl/docks/changelog.txt`, the source of truth) |
| **[[project_code_map]]** | find or add a code file |
| **[[project_audio_model]]** | touch a sound_pool, the mixers, reverb, or the volume/pan/pitch math |
| **[[project_controls]]** | add or change any key binding (and update `mpl/docks/readme.txt`) |
| **[[project_globals_flags]]** | add a feature toggle or a control (it must also go in the Y lock block) |
| **[[project_sound_layout]]** | add a sound path, or reason about the music library |
| **[[project_build_pipeline]]** | touch `build/`, the version, or a release |
| **[[project_nvgt_gotchas]]** | write any `.nvgt` |
| `aidocks/plans/` | start a feature: check for an existing plan first |

## Load-bearing rules (triggers)

- CRLF line endings on `.nvgt/.py/.txt/.bat/.ps1/.md/.ini` (`.gitattributes` pins them). Create new files CRLF, preserve endings on edit, never run a tree-wide normalizer or `sed -i` ([[feedback_line_endings]]).
- `build/version.txt` is the one version source; bump it with each new changelog block ([[feedback_commits_and_version]], [[feedback_changelog_rules]]).
- Player-facing changes get a `mpl/docks/changelog.txt` entry, newest on top, opening with Added / Made it so ... now / Fixed a bug where / Removed; no version numbers inside entries. Keep the `readme.txt` key list in step with any control change ([[feedback_changelog_rules]], [[project_controls]]).
- Offline only; single instance via the `instance` mutex ([[project_overview]]).
- The music library under `mpl/sounds/app/music/` is the user's own, gitignored and not shipped; code must tolerate missing or empty folders ([[project_sound_layout]]).
- The `deps/` files are ported engine code; prefer adapting around them to editing them ([[reference_striderush]]).

## Working style (triggers)

- Confirm before implementing; a discussion or question is a request for a plan, not a go-ahead ([[feedback_working_style]]).
- One question per turn, with a recommendation ([[feedback_working_style]]).
- Describe changes, don't paste code into chat; end editing turns with a short "Files changed:" list and a relaunch note ([[feedback_working_style]]).
- Don't flag or reformat the code's flat indentation; match the surrounding style ([[feedback_working_style]]).
- Commit or push only when asked, in the dev's message style; check the latest commit first ([[feedback_commits_and_version]]).
- Keep this file lean; move detail into memory rather than expanding it here.
