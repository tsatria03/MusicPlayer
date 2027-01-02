---
name: project_keybinder_notes
description: NOTES (not a plan yet) for the "rebind the keyboard-area controls" todo — StrideRush's key_config.nvgt is a pure-script, no-engine-change action-binding library the dev pointed at as the reference to port; how it works and how it would map onto MusicPlayer (dev pointed here 2026-12-31)
metadata:
  type: project
---

Pre-planning notes only, gathered at the dev's request for the unfinished todo "Add the ability to rebind keyboard area controls." Not a plan; no sections, no build order yet. The reference the dev named is StrideRush's key_config.nvgt at games/StrideRush/src/includes/main/deps/key_config.nvgt ([[reference_striderush]]).

## What key_config.nvgt is

A drop-in, pure-script action-binding system. Its own header says it replaces the engine's input_bind / input_conf using only public primitives (key_pressed/down/released/repeating, get_key_code/get_key_name, ini.nvgt, joystick methods), with NO engine rebuild. That is the whole appeal: it is exactly the "script-only, no C++ change" path this todo needs, and it is the dev's own code from a sibling project, so it can be ported rather than written from scratch.

How it works, the parts that matter:
- Actions, not keys. You define named actions ("jump", "dash") and bind one or more key combos to each. The app then asks "did this action fire this frame" instead of reading a specific key. class key_config holds action -> kc_combo[] (keyboard) and action -> kc_joybind[] (joystick).
- Combos as strings. bind_key(action, "LSHIFT+A:release"). Modifiers first, primary key last, optional ":trigger" suffix. Side-agnostic tokens ALT/SHIFT/CTRL/GUI expand into both left and right variants (_kc_expand_modifiers), so "SHIFT+TAB" binds LSHIFT+TAB and RSHIFT+TAB.
- Triggers. enum kc_trigger { press, down, release, repeat, up }. Each binding stores its own trigger. Queries: action_pressed/down/released/repeating/up, plus action_triggered (uses each binding's stored trigger).
- The read-a-key-once-per-frame problem, solved generally. NVGT's key_pressed/released/repeating CONSUME their state on first call. key_config snapshots each key's state once per frame (_capture_key_state, in the right order) and keeps a per-frame "consumed" set so a single-key binding does not double-fire when its key is the primary of a firing multi-key combo. This is the same gotcha MusicPlayer already works around by hand ([[project_nvgt_gotchas]]); routing player keys through key_config would centralize it.
- Its own key-name table. NVGT's get_key_code wants SDL names ("Space", "Left Shift"); key_config keeps a table mapping friendly NVGT-style names (SPACE, LSHIFT, SLASH) to scancodes, with kc_name_to_code / kc_code_to_name.
- INI storage. [keyboard] and [joystick] sections, action=binding lines (section headers are decorative). load/save, plus kc_save_preserving which rewrites bindings in place keeping comments, blank lines, headers and the file's own CRLF.
- UI helpers included. kc_capture_combo(form, prompt) reads keys directly (so Tab, Shift+Tab reach it) and returns a combo string, handling Escape via a menu; kc_choose_trigger() is a menu to pick the trigger type. These need an audio_form and the global menu m + setupmenu.

## How it would map onto MusicPlayer

- The player keys are hardcoded today in handle_player_keys (globals/music.nvgt): direct key_pressed/key_repeating/key_down calls with manual shift_is_down/control_is_down/alt_is_down guards ([[project_controls]]). Porting means defining an action per player key (volume up/down, pan, pitch, the artist/album/track arrow ladder, G/R/O shuffle, space, seek, the A-to-B loop keys, the readouts, the sound toggles, M, the playlist Shift keys, etc.), binding today's keys as defaults, and replacing each direct read with a kc.action_* query. The arrow ladder (plain/Shift/Control arrows) becomes three actions with modifier combos, which is exactly what the side-agnostic expansion is for.
- Leave alone: the Y lock and Escape (Escape is in the form loop via handle_global_escape, not handle_player_keys), and the Alt+letter form accelerators (those are the audio_form's own check_shortcuts, not in the key handler), so rebinding the player keys would not touch them. Decide whether Y and Escape are rebindable at all (probably fixed).
- For cleanliness, route ALL player-area keys through key_config, not a mix, so the frame-cached key state stays consistent (mixing direct key_pressed with key_config's cache on the same key would reintroduce the consume problem).
- The joystick half comes along for free but this app is keyboard-only, so the joystick side can be ignored or stripped.

## How StrideRush wires it, end to end (from the full project, not just the dep)

The dev pointed out the dep alone does not show usage. In StrideRush the integration is:
- One global instance: `key_config controls;` in globals/dec.nvgt, loaded at startup.
- Actions and their defaults live in a shipped keyboard.ini, NOT in code. load_controls() (functions/contfuncts.nvgt) reads it with controls.load_keyboard(path), which creates each action and binds its default keys from the "action=keys" lines. So adding, removing or renaming an action is an edit to the shipped ini, and a migration helper (merge_old_actions) rewrites the file when action names change between versions. keyboard_actions_in_order() gives the rebind list the file's own order.
- Gameplay queries by action NAME, picking the verb per action: controls.action_triggered("jump") respects that binding's own stored trigger, while controls.action_down / action_pressed / action_released("duck") force a trigger for hold-to-duck semantics (globals/player.nvgt). controls.every_trigger_actions is set to the list of actions read by several triggers (fire, duck), whose keys may not be shared with anything.
- The rebind UI (menus/bindings_menu.nvgt) is the reusable part to copy. A read-only view (bindings_text) rebuilds each line from the live bindings, keeping comments and headers. rebind_keyboard_action() shows a list of actions with Add, Edit and Remove buttons. The per-action flow: kc_capture_combo(form, prompt) to capture a combo, then rebind_action_trigger (a "change the trigger?" question, skipped for every-trigger actions) to pick the trigger, then rebind_replace_question (clash detection via controls.actions_using / overlap_count / keyboard_binding_count, a Yes/No that names the clashing actions and warns when one would be left unbound), then rebind_take_over (controls.unbind_combo off the clashing actions), then controls.bind_key, then save via kc_save_preserving which keeps the file's comments, headers and CRLF. Add appends a key, Edit clears the action then binds one, Remove clears after a Yes/No. The Yes/No and trigger menus use the global menu m + setupmenu; the list and capture use audio_form.
- Storage and shipping: StrideRush ships a default keyboard.ini in its data and reads it with read_config / config_exists (loose-or-packed). A missing or broken file is fatal there (alert then stop). MusicPlayer ships assets loose (no packs), so read_config collapses to a plain file read, and a missing file could instead fall back to built-in defaults rather than being fatal.

## Open questions / dependencies to resolve when it becomes a plan

- Where the file lives: key_config is a reusable library; MusicPlayer keeps ported libs in deps/ (and moved its one local helper, setupmenu, to menus/). Decide deps/ vs elsewhere. It would be copied in like the other StrideRush ports ([[project_code_map]]).
- Dependencies, now narrowed: the keyboard path does NOT need ini.nvgt. load_keyboard parses the file line by line itself, and kc_save_preserving reads and rewrites it by hand; only the combined load()/save() use ini, which the keyboard-only use avoids. read_config / config_exists are just a loose-or-packed read, and since MusicPlayer ships loose they collapse to a plain file open, so datafuncts need not be ported. The UI helpers do want the global menu m + setupmenu (present here) and audio_form (present). So the real port is key_config.nvgt itself plus the bindings-menu UI adapted to this app.
- Where the bindings file goes and whether it ships: user key config is runtime state, so likely data/main/config/keybindings.ini, gitignored like settings.plr/session.plr, with the app writing defaults on first run ([[project_build_pipeline]]). Or a shipped default under data/app with user overrides. Decide.
- The rebind UI's home: a "rebind keys" action on the Actions tab or a new Preferences category, listing the actions and using kc_capture_combo to capture each. It would also want a reset-to-defaults.
- Scope of what is rebindable and how conflicts are handled (key_config already has actions_using / overlap_count / unbind_combo and a replace flow for clashes, so the clash-resolution UI can lean on those).

This is a large, cross-cutting change to the live key loop, so it is a multi-section build when it starts. For now these are just notes.
