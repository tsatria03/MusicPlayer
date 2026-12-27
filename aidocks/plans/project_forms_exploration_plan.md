---
name: project_forms_exploration_plan
description: EXPLORING (no code) — the dev's idea to rebuild MusicPlayer around audio forms (form.nvgt tab panels, tree views, preference panels), modelled on FlexRecorder; what the toolkit offers, how the app could map onto it, and the open design questions
metadata:
  type: project
---

Status: SUPERSEDED for actionable work by [[project_forms_build_plan]] (the 2.8 build plan, 2026-12-26); this file stays as background (the toolkit survey, the hybrid rationale, and the effect_space evaluation). Original status: SETTLED FOR NOW (dev, 2026-12-26). Decided: hybrid (forms for library and preferences, live hotkeys stay in a keyboard-area control); FlexRecorder-style structure (a "Category" tab panel with controls assigned per category); and the first form increment is just the Category tab panel plus the Now Playing category (the main keyboard area, reached by Tab). Library, Settings and Effects are deferred and designed one tab at a time, later. No code yet. Prerequisites: the Tab/Enter/Backspace shuffle-key removal and making escape work while locked are DONE ([[project_forms_prereqs_plan]]); and, added 2026-12-26, artist support is now also a prerequisite, moved to the top of the todo ahead of the forms rebuild, so it is built first and the Library tab is designed with artists already in place. Only the todo list and aidocks have changed during exploration. Model: FlexRecorder ([[reference_flexrecorder]]).

## The idea (dev, 2026-12-26)
Make MusicPlayer a form-based application: a real audio_form window with tab panels and tree views, so preferences and features are browsable, screen-reader-focusable controls instead of only keyboard shortcuts. The dev has long wanted a form-based app and thinks this one fits, and that forms would make adding preference panels much easier.

## What the toolkit already offers (form.nvgt, in deps)
The app already ships the full form.nvgt. Its audio_form class has: create_window; create_button; create_slider (value, min, max, unit, step); create_list (items carry an optional id string, get_list_item_id); create_tree_view (with checkboxes and tristate); create_tab_panel plus assign_to_tab (and switch with Ctrl+Tab); create_subform/set_subform; and a monitor() event loop with is_pressed, get_slider/set_slider, get_list_position, get_current_focus. So no new engine work is needed to go form-based; the controls exist. Note: the audio_form is entirely non-visual, a screen-reader and keyboard interface with no on-screen rendering and no mouse; every control is reached by keyboard and announced by speech. So "forms" here never means a visual or mouse UI.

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
Structure, FlexRecorder-style (dev, 2026-12-26): a "Category" tab panel control switches between the categories; the other controls are assigned to their category with assign_to_tab. Tab and Shift+Tab cycle focus between the Category tab panel and the current category's controls; the tab panel announces "Category tab panel", and left/right arrows move between the categories. So on Now Playing you Tab between the Category tab panel and the main keyboard area.

The categories (tabs):
- Now Playing: you reach it, then press Tab to focus a keyboard-area control named something like "main keyboard area" (dev, 2026-12-26). While that control is focused, every live key the app has today works (play/pause, seek, restart, shuffle, folder/track move, the volume/pan/pitch keys, the announcements, A-B loop later), so quick eyes-free control is unchanged. You leave it by tabbing away or switching tabs, so the keyboard area is an ordinary focusable control, not something that auto-grabs keys; this is also how you step out of it.
- Library (DEFERRED, not designed yet): a tree_view of albums (nodes) with their tracks (children) is the rough idea; Enter plays the focused track; later grows the artist grouping. Not in the first form.
- Settings (DEFERRED, not designed yet): checkboxes for the sound-feedback toggles, the spoken readouts, the wait timer, and startup behaviour (random vs resume last), saved via a savedata preffs file. Not in the first form.
Open: whether to ALSO add visible Controls (volume/pan/pitch sliders) and Effects (reverb parameters) tabs, which would duplicate what the keyboard-area keys already do, or keep parameter control in the keyboard area only.

## Effects system: SimpleFighter's effect_space as the model
The dev deleted the earlier effects.nvgt and reverb_space.nvgt and is choosing a better effect script, pointing at games/SimpleFighter/src/includes/builder/audio/effect_space.nvgt (read only, do not modify or name in committed code). Evaluation:
- Reusable here: the eight-effect FX-string vocabulary (freeverb, echo4, lowpass, highpass, chorus, distortion, phaser, flanger); the self-healing apply pattern (iterate every tag, set each mixer to the active fx or the bare clear tag); the preset system (effect_keyword/effect_keys plus list/load/save/rename/delete presets as .sif files per effect type); and build_effect_space's form layout (effect-type list, preset list, per-effect sliders, live test, save/rename/delete buttons) as the Effects-tab template.
- Not reusable: the spatial model (effect_zone bounds, apply_all_effects' coordinate test, apply_effect_pools' hundreds of object pools) and the map-file parsing (read_effect_space, the semantic checks). MusicPlayer has no map or coordinates; it applies effects globally to the music.
So effect_space is a better model than FlexRecorder's effects.nvgt for the eventual forms Effects panel (it adds presets and a full editor), but only its non-spatial parts port. Target for MusicPlayer: a slim effects module applying the chosen fx globally to the music pool (musicpool.mixer), the eight-effect vocabulary, and a preset system, with a form editor adapted from build_effect_space.

Current code state (2026-12-26): effects.nvgt and reverb_space.nvgt were deleted and DSP effects dropped for now at the dev's call. decpool now assigns passthrough mixers directly to musicpool and pool (no pools global), and a stray brace in music.nvgt (which had closed the alt block early and caused an "unexpected }" at line 413) was removed, so the build is unblocked. Reverb has no handler now; it and any other effects will come back with the forms Effects tab, modelled on effect_space above.

## Open design questions (for the dev, one at a time)
RESOLVED:
- Full forms vs hybrid: HYBRID, settled (dev, 2026-12-26). Forms for library and preferences; live hotkeys stay.
- Preserving eyes-free control: answered by the ct_keyboard_area control, which carries the live keys so hotkeys keep working regardless of form focus (2026-12-26).

SCOPE (dev, 2026-12-26): build and design ONE tab at a time. The first form increment is just the Category tab panel plus the Now Playing category (the main keyboard area). Library, Settings and Effects are DEFERRED and each designed later when the dev is ready ("We do not need the library tab yet").

STILL OPEN (deferred until their tab is taken up):
- A: whether a Controls (sliders) tab is ever added. Not now; the first form is Now Playing only. The tradeoff, if revisited, is NOT visual or mouse access (the form is non-visual, screen-reader only) but discoverability: the keyboard-area keys are fast but must be memorized, while tabbable, spoken sliders are slower but easier for someone learning the app.
- B (with the Library tab): library scale, how large real libraries get and whether to lazy-load tracks per album node.
- C (with the lock/shuffle-key todos): how the keyboard lock and exit behave under forms.

## Relation to existing todo items
Artist support is now a PREREQUISITE of the forms work (dev, 2026-12-26), at the top of the todo ahead of the forms rebuild: build artist support first, then the Library tab is designed with it in place. "Remember settings between sessions" is the Settings tab plus savedata. The lock and pre-configured-shuffle-key items are DONE ([[project_forms_prereqs_plan]]). Nothing about the form tabs themselves is decided beyond Now Playing; this file captures the exploration.

## Decisions log
- 2026-12-26: form.nvgt confirmed to have a keyboard area control (ct_keyboard_area, create_keyboard_area). It is a focusable control that suspends the form's Enter and Tab handling so the app reads raw keys inside it. This makes the hybrid viable: the current live hotkeys can live inside a keyboard-area control (for example a Now Playing tab), with Library and Settings as ordinary form tabs.
- 2026-12-26 (dev): leaning hybrid, given the keyboard area exists. The dev accepts that the Tab, Enter and Backspace shuffle-to-folder keys MUST be removed first, since those three are structural in a form (move focus, activate, edit) and would conflict even with a keyboard area present. So the existing todo "Remove the pre-configured shuffling keys, tab, enter, backspace" ([[feedback_todo_list]]) becomes a prerequisite of the forms work, not an independent cleanup. Direction not yet finalised; confirm before any plan is written.
- 2026-12-26 (dev): hybrid direction SETTLED. The build sequence is: remove the Tab/Enter/Backspace shuffle keys first, then build the form shell, then move pieces in. Still to discuss: what the form offers (the tabs and controls, see the draft layout above).
- 2026-12-26 (dev): Now Playing tab interaction settled. The keyboard area is a normal focusable control, named like "main keyboard area"; you reach the Now Playing tab, press Tab to focus the keyboard area, use the live keys there, and Tab away or switch tabs to leave. This replaces the earlier open worry about a dedicated exit key: entering and leaving is just Tab focus.
- 2026-12-26 (dev): form structure is FlexRecorder-style. A "Category" tab panel control holds the categories; controls are assigned per category with assign_to_tab; Tab/Shift+Tab cycle between the Category tab panel and the current category's controls; the tab panel announces "Category tab panel" and left/right arrows change category. The Now Playing category's control is the main keyboard area.
