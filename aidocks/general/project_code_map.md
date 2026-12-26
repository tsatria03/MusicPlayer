---
name: project_code_map
description: Where MusicPlayer's code lives (entry mpl.nvgt, the glob include chain, deps vs functions vs globals vs menus) and what each globals file does
metadata:
  type: project
---

All code is under src/. The runtime reads assets from mpl/ ([[project_launcher_and_cwd]]).

## Entry and include chain

- src/mpl.nvgt: `void main()`. Initializes the reverb and sound pools, shows the window, guards against a second instance, then calls `musplay()`.
- src/includes/includes.nvgt: the one include the entry pulls in. It includes version.nvgt, then glob-includes main/deps/*, main/functions/*, main/globals/*, main/menus/* (a glob only reaches files directly in that folder). It also defines the typedefs `usmall` (uint8) and `small` (int8).
- src/includes/version.nvgt: `string version`, the single version value, generated from build/version.txt and never hand-edited ([[feedback_commits_and_version]]).

## deps (ported engine code, read only in spirit)

main/deps/ holds NVGT/BGT library files copied in largely unmodified: bgt_compat.nvgt, instance.nvgt, speech.nvgt, form.nvgt (5000+ lines, the audio form), form_menu.nvgt, sound_pool.nvgt, rotation.nvgt, token_gen.nvgt, fade_pool.nvgt (fade helpers, `fade_volume_pool` used on exit), and setupmenu.nvgt (the only locally written dep: configures the shared `form_menu m`). Treat these as upstream: prefer adapting around them to editing them, and see [[reference_striderush]] for provenance.

## functions

main/functions/ holds two helper files, both pulled in by the glob; all game-coupled so they only compile inside the app:
- extrafuncts.nvgt: general helpers `alt_is_down`/`control_is_down`/`shift_is_down`, `clamp`, `min`, `max` (these three are game-defined, not engine built-ins), `format_time` (ms to M:SS), `strip_extension`, `strip_directory`.
- musicfuncts.nvgt: the library navigation helpers `get_new_album` and `get_new_track` (directional cycle over the library, direction 1 prev, 2 next, 3 random). Split out of extrafuncts by the dev on 2026-12-25 (commit e46b382); `find_sound` was removed in the same change.

## globals

main/globals/ holds the app state and behavior:
- dec.nvgt: every global, including the many int toggle flags and the lock state ([[project_globals_flags.md]] / [[project_globals_flags]]), the `musicvolume`/`musicpan`/`musicpitch` values, the pools (`musicpool`, `pool`, `spool`), `effectstimer`, and the shared menu `m`.
- decpool.nvgt: `initialize_sound_pools()` gives musicpool and pool a mixer.
- music.nvgt: `musplay()`, the one big key-polling run loop and all playback/shuffle control ([[project_controls]]).
- effects.nvgt: the volume, pan and pitch scroll/step/reset functions, with the semitone pitch math ([[project_audio_model]]).
- reverb_space.nvgt: the `reverb_effect` class and the freeverb mixer wiring ([[project_audio_model]]).

## menus

main/menus/menu.nvgt: `exitmenu()`, the escape confirmation built on the shared `m` via setupmenu().
