---
name: project_code_map
description: Where MusicPlayer's code lives (entry mpl.nvgt, the glob include chain, deps vs functions vs globals vs menus) and what each globals file does
metadata:
  type: project
---

All code is under src/. The runtime reads assets from mpl/ ([[project_launcher_and_cwd]]).

## Entry and include chain

- src/mpl.nvgt: `void main()`. Sets the pitch limits, initializes the sound pools, guards against a second instance, then calls `show_player()` (menus/menu.nvgt), which creates the form window.
- src/includes/includes.nvgt: the one include the entry pulls in. It includes version.nvgt, then glob-includes main/deps/*, main/functions/*, main/globals/*, main/menus/* (a glob only reaches files directly in that folder). It also defines the typedefs `usmall` (uint8) and `small` (int8).
- src/includes/version.nvgt: `string version`, the single version value, generated from build/version.txt and never hand-edited ([[feedback_commits_and_version]]).

## deps (ported engine code, read only in spirit)

main/deps/ holds NVGT/BGT library files copied in largely unmodified: bgt_compat.nvgt, instance.nvgt, speech.nvgt, form.nvgt (5000+ lines, the audio form), form_menu.nvgt, sound_pool.nvgt, rotation.nvgt, token_gen.nvgt, fade_pool.nvgt (fade helpers, `fade_volume_pool` used on exit), savedata.nvgt (Mason's dictionary-to-file class, used by the preferences helpers), virtual_dialogs.nvgt (the `virtual_dialogs` class exposing input_box/message_box/question/alert over a private audio_form; the global `vd` drives the effect-preset name prompts and confirmations, ported in for Section 4c), and setupmenu.nvgt (the only locally written dep: configures the shared `form_menu m`). Treat these as upstream: prefer adapting around them to editing them, and see [[reference_striderush]] for provenance.

## functions

main/functions/ holds three helper files, all pulled in by the glob; all game-coupled so they only compile inside the app:
- extrafuncts.nvgt: general helpers `alt_is_down`/`control_is_down`/`shift_is_down`, `clamp`, `min`, `max` (these three are game-defined, not engine built-ins), `format_time` (ms to M:SS), `strip_extension`, `strip_directory`, `split_lines` (CRLF/CR/LF-tolerant line split, used by the preset reader).
- savefuncts.nvgt: persistence helpers. `readpreffs`/`writepreffs` load and save preferences over `savedata st` (the savedata preferences layer). As of the 5a General pass they persist `askonquit` (reading it only when its key exists so the default survives first run); 5b extends the same pattern to the rest of the settings. The effect-preset helpers (Section 4c) live here too but use plain key=value .mpf file I/O, NOT savedata: `list_effect_presets`, `load_effect_preset`/`save_effect_preset` (read into / write from the six sliders), `rename_effect_preset`, `delete_effect_preset`, `sanitize_preset_name` ([[project_forms_build_plan]]).
- musicfuncts.nvgt: the library helpers over sounds/app/music/artists ([[project_sound_layout]]). `get_new_artist`/`get_new_album`/`get_new_track` (directional cycle, 1 prev, 2 next, 3 random re-roll); `shuffle_current`/`change_album`/`change_artist` (destroy the current sound and play a new track/album/artist); and the `act_*` player-action helpers (prev/next/shuffle for artist/album/track, play/pause, restart) that play the feedback blip then call the change, shared by the keyboard keys and the Player tab's "playing" tree; and `play_track(artist, album, track)`, which sets the selection and plays one track chosen in the Player tab's "Music" library tree ([[project_controls]], [[project_forms_build_plan]]).

## globals

main/globals/ holds the app state and behavior:
- dec.nvgt: every global, including the int toggle flags and the lock state ([[project_globals_flags]]), the `askonquit` preference (1 = escape shows the exit menu, 0 = escape quits straight away), the three window-focus preferences `muteaudiounfocused`/`mutespeechunfocused`/`pausemusicunfocused` (used by globals/focus.nvgt), the `musicvolume`/`musicpan`/`musicpitch` values, the `artisttype`/`albumtype`/`tracktype` selection, the pools (`musicpool` for the music, `feedbackpool` for the feedback blips, `spool` for menu sounds), `effectstimer`, the shared menu `m`, the `audio_form f` (the forms rebuild's window), the `audio_form prefs` (the Preferences tab's nested subform treebook), the `virtual_dialogs vd` (for the effect-preset dialogs), and `savedata st` with `preffsdir` for persistence.
- decpool.nvgt: `initialize_sound_pools()` gives musicpool and feedbackpool a mixer.
- music.nvgt: `start_playback()` (pick a random artist/album/track and play) and `handle_player_keys()` (one frame of the live keys, including the embedded escape exit prompt; when `askonquit` is 0 escape skips the prompt and quits straight away); both are called by `show_player()`. This was the old `musplay()` loop, split for the forms rebuild ([[project_controls]], [[project_forms_build_plan]]).
- controls.nvgt: the volume, pan and pitch scroll/step/reset functions, with the semitone pitch math ([[project_audio_model]]). Renamed from the old effects.nvgt. (The reverb_space.nvgt reverb was removed in 2.7; DSP effects returned as globals/effects.nvgt in the forms rebuild's Section 4, [[project_forms_build_plan]].)
- focus.nvgt: window-focus behaviors (Preferences > Window, Section 5b). `focus_mute_check` (drops `sound_master_volume` to -100 while `is_window_active()` is false, if muteaudiounfocused is on; restores to 0), `focus_pause_check` (pauses the music on losing focus, resumes only what it paused), `speech_away` (gated inside `speak()` in deps/speech.nvgt so speech stays silent while unfocused), and `focus_check` (runs the first two each frame from show_player's loop). The three flags live in dec.nvgt.
- effects.nvgt: the DSP effects core (Section 4). `effectsenabled` (master on/off, toggled by Alt+E), `current_fx`/`current_tag`, `apply_music_fx()` (self-healing over the eight fx tags on musicpool and feedbackpool), and the per-type helpers `effect_tag`/`cfg_slider`/`configure_effect_sliders`/`build_fx` that the Effects tab uses, plus the preset-support helpers `effect_keyword` (type to folder name), `effect_keys` (the parameter key names per type, matching the slider labels and the .mpf files) and `fill_effect_presets` (refill the Effects-tab preset list for a type) ([[project_audio_model]]).

## menus

main/menus/menu.nvgt: `show_player()`, the main player form (the forms rebuild, [[project_forms_build_plan]]): the audio_form window, the Category tab panel, and the Player tab's keyboard area and "playing" action tree, plus the Library tab's full "Music" library tree (Enter/Space plays the focused track via play_track()), and the Controls tab's volume/pitch/pan sliders (two-way bound; reset buttons reuse controls.nvgt), and the Effects tab's effect-type list, preset list and six reusable parameter sliders (reconfigured per type via effects.nvgt; audible only when Alt+E has effects on) with Delete/Rename/Save preset buttons (preset file I/O in savefuncts.nvgt, name prompts and confirmations via the global `vd`), and the Preferences tab's nested subform (`audio_form prefs`, assigned to the tab via create_subform) holding a Sections treebook; its General page's "Ask to quit" checkbox (5a) and its Window page's three unfocused mute/pause checkboxes (5b, behavior in globals/focus.nvgt) are bound to their flags and auto-saved on change via a combined check in the loop; Audio and Speech pages still to come. The escape exit prompt is embedded in `handle_player_keys()` (music.nvgt), still built on the shared `m` via setupmenu().
