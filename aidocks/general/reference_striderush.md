---
name: reference_striderush
description: StrideRush (games/StrideRush) is the dev's sibling NVGT project; its aidocks are the model for this one and the source of the shared engine code, build tools, and working conventions; read only, never edit it from here
metadata:
  type: reference
---

The dev's StrideRush lives at C:\Users\tonys\OneDrive\Documents\github\tsatria03\games\StrideRush. It is an audio-only NVGT game by the same dev, much further along, and it is the template this project's memory and conventions were copied from on 2026-12-25.

What MusicPlayer shares with it:
- The engine: legacy NVGT at C:\nvgt (BASS). The deps under src/includes/main/deps (form, form_menu, sound_pool, speech, instance, rotation, token_gen, bgt_compat, fade_pool) are the same ported library files.
- The launcher pattern: a Python launcher that runs the .nvgt with cwd set to the asset folder, syncs version.txt into version.nvgt, and captures compile errors ([[project_launcher_and_cwd]]).
- The build tools: build/tools.py reads a shared ~/.game_tools/tools.ini ([[project_build_pipeline]]).
- The aidocks layout and the CLAUDE.md-as-dispatcher style ([[feedback_memory_folder_layout]]).
- The changelog conventions ([[feedback_changelog_rules]]) and the CRLF line-ending rule ([[feedback_line_endings]]).

How to use it: StrideRush is reference material, read only. Read its aidocks (especially the NVGT/AngelScript gotcha memories, [[project_nvgt_gotchas]]) and its code when you need a pattern, then write the adapted version here. Never modify StrideRush from this project, and never assume a StrideRush rule, date or dev quote applies to MusicPlayer unchanged: the dev confirmed the aidocks setup for MusicPlayer, but the detailed working rules were inferred from StrideRush and this repo's own artifacts and should be reconfirmed as they come up.
