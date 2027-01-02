---
name: project_launcher_and_cwd
description: mpl/mpl.py launches src/mpl.nvgt against C:\nvgt with cwd=mpl/ (so data paths resolve under mpl/ while #include resolves under src/), syncs version.txt into version.nvgt, hides its console, and captures compile errors to mpl/errors.txt
metadata:
  type: project
---

The launcher is mpl/mpl.py. It is the same cwd trick the dev's games use (StrideRush's sdr.py, [[reference_striderush]]), so the code-and-assets split works.

## The cwd trick

mpl.py runs `C:\nvgt\nvgt.exe` on src/mpl.nvgt with cwd set to the mpl/ folder. So every cwd-relative path in the code (for example "sounds/app/music/..." and the dock paths) resolves under mpl/, while `#include` paths resolve relative to src/. That is why the source is in src/ but the sounds, docks and lib it reads at runtime live in mpl/.

The one exception, as of 3.2: the two savedata stores (session.plr and settings.plr) no longer resolve under mpl/. They use an absolute path, `DIRECTORY_APPDATA + "tsatria03/MusicPlayer/"` (the `APPDATA_DIR` const in dec.nvgt), with the session in saves/ and the settings in preffs/, matching StrideRush's AppData layout so app updates never touch the user's files ([[project_globals_flags]]). Everything else (sounds, docks, lib, and the playlist and effect-preset data under data/app) is still cwd-relative under mpl/.

## What the launcher does

- Version sync: before launch it reads build/version.txt (the single source of truth) and, only if the value changed, rewrites src/includes/version.nvgt to `string version = "<value>";` with CRLF. So bumping version.txt and relaunching is all it takes to change the version when running from source, no compile needed ([[feedback_commits_and_version]]).
- It runs the console nvgt.exe (not nvgtw.exe) with CREATE_NO_WINDOW so no console shows, yet NVGT's compile output is captured to a temp log.
- It hides its own console window, since the launcher itself lives a few seconds while it watches for an early exit.
- Error capture: it waits COMPILE_WAIT (5) seconds. A failed compile exits fast with a non-zero code, so the launcher writes the captured output to mpl/errors.txt and shows a MessageBox. A clean compile keeps running (the app window is up), so the launcher detaches and leaves it. An absent or empty errors.txt means no errors; a clean launch deletes any stale errors.txt first.

## Engine

The runtime is the legacy NVGT fork at C:\nvgt (BASS audio), the same pinned engine the sibling projects target. The shared build tools read the nvgt path from ~/.game_tools/tools.ini ([[project_build_pipeline]]).

The dev runs mpl.py, never Claude (dev, 2026-12-25): Claude edits the source, the dev relaunches. Same for building. See [[feedback_dev_runs_and_builds]].
