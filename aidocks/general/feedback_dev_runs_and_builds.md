---
name: feedback_dev_runs_and_builds
description: only the dev runs and builds MusicPlayer; Claude edits the source and the dev relaunches mpl.py (mostly running, since the dev has to anyway) and runs build/tools.py to build; don't launch or build yourself
metadata:
  type: feedback
---

Only the dev runs and builds this app. Claude's job is to edit the source; the dev relaunches to see the change. Do not run mpl/mpl.py or build with build/tools.py yourself.

**Why:** the dev (2026-12-25): "I'm the only one that is allowed to run/build if we fix code. Mostly run since I'll need to do that anyway." After a code change the dev will be launching it regardless, so there is no value in Claude trying to launch it, and it matches the dev's established rule on the sibling project ([[reference_striderush]]).

**How to apply:**
- After editing source, end the turn with a short files-changed list and tell the dev to relaunch ([[feedback_working_style]]); don't call mpl.py or nvgt.exe.
- A failed launch writes compile errors to mpl/errors.txt ([[project_launcher_and_cwd]]); ask the dev to relaunch and share that file rather than running the compile yourself.
- Building the release (build/tools.py) is likewise the dev's to run ([[project_build_pipeline]]).
