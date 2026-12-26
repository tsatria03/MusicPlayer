---
name: project_forms_exploration_plan
description: EXPLORING (no code) — the dev's idea to rebuild MusicPlayer around audio forms (form.nvgt tab panels, tree views, preference panels), modelled on FlexRecorder; what the toolkit offers, how the app could map onto it, and the open design questions
metadata:
  type: project
---

Status: EXPLORING (2026-12-26). DIRECTION SETTLED (dev, 2026-12-26): hybrid, forms for the library and preferences while the live hotkeys stay, carried inside a keyboard-area control. Still discussing what the form will offer (its tabs and controls). No code yet. When built, the sequence is: remove the Tab/Enter/Backspace shuffle keys first (prerequisite), then build the form shell, then move pieces in. Only the todo list and aidocks may change during exploration. The concrete model is FlexRecorder ([[reference_flexrecorder]]).

## The idea (dev, 2026-12-26)
Make MusicPlayer a form-based application: a real audio_form window with tab panels and tree views, so preferences and features are browsable, screen-reader-focusable controls instead of only keyboard shortcuts. The dev has long wanted a form-based app and thinks this one fits, and that forms would make adding preference panels much easier.

## What the toolkit already offers (form.nvgt, in deps)
The app already ships the full form.nvgt. Its audio_form class has: create_window; create_button; create_slider (value, min, max, unit, step); create_list (items carry an optional id string, get_list_item_id); create_tree_view (with checkboxes and tristate); create_tab_panel plus assign_to_tab (and switch with Ctrl+Tab); create_subform/set_subform; and a monitor() event loop with is_pressed, get_slider/set_slider, get_list_position, get_current_focus. So no new engine work is needed to go form-based; the controls exist.

## The FlexRecorder pattern (the model)
See [[reference_flexrecorder]]. Its player screen is a while(true) loop with a do_build flag: on build it calls form.reset(), form.create_window(...), creates a "Category" tab panel with Player/Controls/Effects items, then creates buttons and sliders and assigns each to a tab with assign_to_tab. Each frame it calls form.monitor(), then reads the controls (get_slider for volume/pitch/pan, is_pressed for buttons, get_list_position for the effect list) and drives the SAME sound engine underneath. Changing the effect list sets do_build=true and rebuilds so the right sliders show. Escape leaves. A separate preferences form (lists for device, rate, quality; Okay/Cancel) saves via writepreffs. Persistence uses a savedata class (a dictionary serialized to a file, optional encryption).

## How MusicPlayer could map onto forms
The audio core (sound_pool musicpool/pool/spool, the mixers, reverb_space, the get_new_album/get_new_track helpers) stays unchanged; only the control surface changes. A tabbed main window could be:
- Now Playing: play/pause, the current track and folder readout, seek, restart, A-B loop.
- Controls: volume, pan and pitch sliders with reset buttons (replacing the live E/Q/W/S/etc. keys, or alongside them).
- Effects: the reverb toggle and its parameters, room for more FX later.
- Library: a tree_view with albums as nodes and tracks as children (natural home for the artist-support todo); lazy-load tracks per album because a library can hold thousands of files.
- Settings: checkboxes for the sound-feedback toggles, the spoken readouts and the wait timer, plus startup behaviour (random vs resume last), all saved with a savedata-style preffs file (this subsumes the "remember settings" todo).

## Proposed form layout (DRAFT, under discussion, nothing decided)
A tabbed main window. Candidate tabs:
- Now Playing: a keyboard-area control holding every live key the app has today (play/pause, seek, restart, shuffle, folder/track move, the volume/pan/pitch keys, the announcements, A-B loop later), so quick eyes-free control is unchanged. Plus, optionally, a couple of readout labels.
- Library: a tree_view of albums (nodes) with their tracks (children); Enter plays the focused track; later grows the artist grouping. Lazy-load tracks per album for big libraries.
- Settings: checkboxes for the sound-feedback toggles (playback, adjustment, shuffle sounds), the spoken readouts, the wait timer, and startup behaviour (random vs resume last), with an Okay that saves via a savedata preffs file.
Open: whether to ALSO add visible Controls (volume/pan/pitch sliders) and Effects (reverb parameters) tabs, which would duplicate what the keyboard-area keys already do, or keep parameter control in the keyboard area only.

## Effects system: SimpleFighter's effect_space as the model
The dev deleted the earlier effects.nvgt and reverb_space.nvgt and is choosing a better effect script, pointing at games/SimpleFighter/src/includes/builder/audio/effect_space.nvgt (read only, do not modify or name in committed code). Evaluation:
- Reusable here: the eight-effect FX-string vocabulary (freeverb, echo4, lowpass, highpass, chorus, distortion, phaser, flanger); the self-healing apply pattern (iterate every tag, set each mixer to the active fx or the bare clear tag); the preset system (effect_keyword/effect_keys plus list/load/save/rename/delete presets as .sif files per effect type); and build_effect_space's form layout (effect-type list, preset list, per-effect sliders, live test, save/rename/delete buttons) as the Effects-tab template.
- Not reusable: the spatial model (effect_zone bounds, apply_all_effects' coordinate test, apply_effect_pools' hundreds of object pools) and the map-file parsing (read_effect_space, the semantic checks). MusicPlayer has no map or coordinates; it applies effects globally to the music.
So effect_space is a better model than FlexRecorder's effects.nvgt for the eventual forms Effects panel (it adds presets and a full editor), but only its non-spatial parts port. Target for MusicPlayer: a slim effects module applying the chosen fx globally to the music pool (musicpool.mixer), the eight-effect vocabulary, and a preset system, with a form editor adapted from build_effect_space.

Current code state (2026-12-26): effects.nvgt and reverb_space.nvgt were deleted and DSP effects dropped for now at the dev's call. decpool now assigns passthrough mixers directly to musicpool and pool (no pools global), and a stray brace in music.nvgt (which had closed the alt block early and caused an "unexpected }" at line 413) was removed, so the build is unblocked. Reverb has no handler now; it and any other effects will come back with the forms Effects tab, modelled on effect_space above.

## Open design questions (for the dev, one at a time)
1. Full forms, or hybrid? The app's identity since 2.0 was deliberately "no menus, launch straight into playback, instant FPS-key control" (2.0 even removed the old controls and shuffle menus). A full-form rebuild reverses that. A hybrid keeps the live global hotkeys (via keyhook, as FlexRecorder installs) for quick eyes-free playback and parameter nudges, and adds forms only for the library and preferences. Recommendation: hybrid first (forms for library and settings, hotkeys stay), then decide whether to move playback controls into forms too.
2. How to preserve quick, eyes-free parameter control if volume/pan/pitch become sliders (sliders need focus; keyhook can keep the hotkeys working regardless of focus).
3. Library scale: how big are real libraries, and do we lazy-load tracks per album node.
4. How the keyboard lock and exit behave under forms, which interacts with the two lock/shuffle-key todo items.

## Relation to existing todo items
Artist support fits the Library tree. "Remember settings between sessions" is the Settings tab plus savedata. The lock and pre-configured-shuffle-key items would be reconsidered under a form model. None of this is decided; this file only captures the exploration.

## Decisions log
- 2026-12-26: form.nvgt confirmed to have a keyboard area control (ct_keyboard_area, create_keyboard_area). It is a focusable control that suspends the form's Enter and Tab handling so the app reads raw keys inside it. This makes the hybrid viable: the current live hotkeys can live inside a keyboard-area control (for example a Now Playing tab), with Library and Settings as ordinary form tabs.
- 2026-12-26 (dev): leaning hybrid, given the keyboard area exists. The dev accepts that the Tab, Enter and Backspace shuffle-to-folder keys MUST be removed first, since those three are structural in a form (move focus, activate, edit) and would conflict even with a keyboard area present. So the existing todo "Remove the pre-configured shuffling keys, tab, enter, backspace" ([[feedback_todo_list]]) becomes a prerequisite of the forms work, not an independent cleanup. Direction not yet finalised; confirm before any plan is written.
- 2026-12-26 (dev): hybrid direction SETTLED. The build sequence is: remove the Tab/Enter/Backspace shuffle keys first, then build the form shell, then move pieces in. Still to discuss: what the form offers (the tabs and controls, see the draft layout above).
