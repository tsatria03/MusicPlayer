---
name: project_forms_build_plan
description: The 2.8 build plan, rebuild MusicPlayer around a non-visual audio_form with five tabs (Player, Library, Controls, Effects, Preferences), hybrid so the live hotkeys stay in a keyboard area, FlexRecorder-structured; the sections, the sub-sections for Effects and Preferences, and the settled per-tab design
metadata:
  type: project
---

Status: DRAFT, settling (2026-12-26). Target version 2.8. This is the actionable build plan for the forms rebuild; it supersedes the actionable parts of [[project_forms_exploration_plan]], which stays as background (toolkit survey, the hybrid rationale, the effect_space evaluation). No code yet: the dev commits this plan before any section is built, one go-ahead per section (and per sub-section for 4 and 5), docks last. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Scope
Rebuild the keyboard-only app into a non-visual audio_form (screen-reader and keyboard, no visuals or mouse) with five tabs, keeping every current live key working. Hybrid: forms for browsable controls, live hotkeys preserved inside a keyboard-area control. The audio core (sound_pool musicpool/pool/spool, the artist/album/track helpers in musicfuncts, the volume/pan/pitch math) is unchanged; only the control surface is added on top ([[project_code_map]], [[project_audio_model]], [[project_controls]]).

## Settled design
- Toolkit: form.nvgt already ships everything needed (create_window, create_tab_panel/assign_to_tab, create_button, create_slider, create_list, create_tree_view with checkbox/tristate, assign_to_tree_node, ct_keyboard_area/create_keyboard_area, monitor()). No engine work.
- Structure (FlexRecorder-style): a "Category" tab panel holds the five tabs; left/right arrows switch tabs; Tab and Shift+Tab move focus between the tab panel and the current tab's controls. Model: [[reference_flexrecorder]] (its show_recording loop with a do_build rebuild flag).
- One changelog entry per tab: five entries for 2.8, written in the docks section.
- Control order within any tab or page: inputs, then sliders, then lists, then checkboxes, then buttons ([[feedback_form_control_order]]); this app has no inputs, so it is sliders, lists, checkboxes, buttons.
- Preferences apply instantly (no Save/Cancel button); persistence is quiet via savedata.

## The five tabs (order fixed)
1. Player (renamed from "Now Playing"): a keyboard-area control (ct_keyboard_area) carrying ALL of today's live keys (play/pause, seek, restart, the artist/album/track ladder, G/R/O shuffle, the Slash/Semicolon/Apostrophe readouts, volume/pan/pitch, lock, and A-B loop later). Reach the Player tab, press Tab to focus the keyboard area, use the live keys, Tab away or switch tabs to leave. The keyboard area suspends the form's own Enter/Tab so raw keys reach the app.
2. Library: a tree view labeled "Music". Artist nodes, album children, track grandchildren (matching artisttype/albumtype/tracktype, [[project_sound_layout]]). Enter on a track plays it (sets the three globals and starts playback); opens focused on the currently playing track; browse-only (no rename/delete); tracks loaded lazily when an album node expands, because libraries can be huge.
3. Controls: volume, pan and pitch sliders with reset buttons, wired to the same audio core the keys drive (so slider and key stay in sync).
4. Effects: one effect at a time (stacking declined by the dev), with presets. Sub-sections below.
5. Preferences: a treebook (the foobar-style nested tree, formtree_book_nested pattern): an outer Sections tree whose nodes reveal per-category pages via assign_to_tree_node. Settings apply instantly. Six categories: General, Audio, Feedback, Playback, Speech, Window. Navigation and per-category controls are detailed in the "Preferences treebook" section below. Sub-sections below.

## Build sections (6; docks last)
- Section 1: form shell plus Player tab. Build the audio_form window, the Category tab panel, Tab/Shift+Tab focus cycling, left/right tab switching, and escape handling, then move today's key-polling loop into a keyboard-area control as the Player tab. Milestone: the app behaves exactly as it does now, but inside a form. (This is the exploration plan's stated first increment.)
- Section 2: Library tab. The Music tree (artist/album/track), Enter plays, opens on the current track, lazy-loaded per album node.
- Section 3: Controls tab. Volume/pan/pitch sliders and reset buttons bound to the audio core.
- Section 4: Effects tab (sub-sections):
  - 4a: effects core. The tagged fx-string vocabulary (freeverb, echo4, lowpass, highpass, chorus, distortion, phaser, flanger) applied live to musicpool.mixer via the clear/add/apply pattern; reverb returns here.
  - 4b: the live Effects tab UI. An effect-type list (with a "none" entry) plus dynamic parameter sliders that rebuild on type change, applied live as you adjust, FlexRecorder-style.
  - 4c: the preset system. list/load/save/rename/delete per effect type, adapted from the NON-spatial helpers of SimpleFighter's effect_space (effect_keyword, effect_keys, the preset file I/O, name sanitizing); all spatial, zone and map-file parts dropped. Effects apply globally to the music. Presets live at mpl/data/app/effects/<type>/<name>.mpf (the dev's layout and extension, .mpf not the source's .sif; a default.mpf per effect type is already seeded), read and written through savefuncts.nvgt over the savedata.nvgt class.
- Section 5: Preferences tab (sub-sections):
  - 5a: the Preferences treebook UI. The outer Sections tree (General, Audio, Feedback, Playback, Speech, Window) with each category's page assigned via assign_to_tree_node; controls bound to the app's live state so a change applies instantly, no Save button. Per-category controls and navigation are in the "Preferences treebook" section below. 2.8 builds all six category pages and ships the settings that back cleanly; the Playback items and any setting needing heavier plumbing land in later versions.
  - 5b: persistence. Save settings through savefuncts.nvgt (the save-load helpers, currently an empty stub) over the savedata.nvgt class, writing on change or exit and loading at launch, so preferences and effect presets survive between sessions.
- Section 6: docks, last. Five changelog entries (one per tab), the readme rewrite, and moving the forms todo items to finished ([[feedback_changelog_rules]], one entry per tab; the 2.8 block cap is 10 entries).

Build order: 1, 2, 3, 4a, 4b, 4c, 5a, 5b, 6. One go-ahead each.

## Preferences treebook: navigation and categories
Navigation. The app's Category tab panel holds the five tabs; left/right switch tabs. In the Preferences tab, Tab focuses the inner Sections tree (the treebook's outer half); up/down pick a category; Tab again steps into that category's page; Shift+Tab steps back out. Focus ladder: Category panel, Sections tree, category page. Every setting applies instantly.

Control order on each page follows [[feedback_form_control_order]]: sliders, then lists, then checkboxes, then buttons (no inputs in this app).

The six categories and their controls:
- General: checkboxes, "Ask to quit the app when pressing escape" (governs the existing exit menu; off quits straight away) and the adjustment wait-timer toggle.
- Audio: a Master volume slider (the engine's global output, sound_master_volume, distinct from the Controls tab's music volume), then a Select output device list (embedded on the page, FlexRecorder style, not a button-to-submenu), then an "Enable global volume fading" checkbox (the fade_pool behavior for volume and pitch, [[project_audio_model]]).
- Feedback (renamed from "Sound"): checkboxes for adjustment sounds, playback sounds, shuffle sounds, and seek and skip feedback.
- Playback (filled in later versions): start on the last track vs random, seek amount, and track-end behavior (repeat/next/random).
- Speech: checkboxes for the spoken readouts, then Configure voice and Preview voice buttons (tts_config).
- Window: checkboxes, mute audio when not focused, mute speech when not focused, and pause the music when not focused.

Borrowed settings, translated from StrideRush's settings_menu and FlexRecorder's prefsmenu into this app: ask-to-quit-on-escape, global volume fading, select output device, configure and preview voice, master volume, and mute audio/speech (and pause) when unfocused. StrideRush uses a Save/Cancel model and a button-to-submenu device chooser; MusicPlayer instead applies instantly and embeds the device list, per the decisions below.

## Relation to the self-contained todo items
Four todo items are Playback-category settings that land in LATER versions, each adding its row to the Playback page that 2.8 builds: make the seek amount adjustable; start on the last album and track vs random; the track-end choice (repeat/next/random); and remember settings between sessions (which is really the savedata layer from 5b applied to the control and sound state). So 2.8 builds the Preferences home and the Playback category shell; those features fill it in afterward without rework.

## Open / to confirm when reached
- Lock and exit under forms: how applock (the central gate) and the Escape exit menu behave once there is form focus and a keyboard area. Confirm when Section 1 is built. ([[project_globals_flags]], [[project_controls]])
- Effects stacking: DECLINED (single effect only); the tag mechanism would allow it, so a later version could add per-effect enables without redoing 4a.

## Decisions log
- 2026-12-26: 2.8 is the forms rebuild; the self-contained features are deferred to later versions.
- 2026-12-26: five tabs, Player (renamed from Now Playing), Library, Controls, Effects, Preferences, in that order; one changelog entry per tab.
- 2026-12-26: Library is its own tab after Player (not baked into Player), holding a tree view labeled "Music".
- 2026-12-26: six build sections, docks last; Sections 4 (Effects) and 5 (Preferences) get sub-sections.
- 2026-12-26: Effects modeled on FlexRecorder's effects tab (live apply, dynamic sliders) plus SimpleFighter effect_space's non-spatial preset helpers; one effect at a time, presets yes, stacking declined.
- 2026-12-26: Preferences uses the treebook method (the foobar-style nested tree, formtree_book_nested pattern, assign_to_tree_node), confirmed by the dev. (Initial categories were General, Playback, Sound, Speech; reworked later the same day, see below.)
- 2026-12-26: Preferences settings apply instantly (no Save/Cancel), unlike StrideRush's save-on-confirm; persistence is quiet via savefuncts.nvgt over savedata.nvgt.
- 2026-12-26: Preferences categories reworked to six: General, Audio, Feedback (renamed from Sound), Playback, Speech, Window. Added borrowed settings from StrideRush's settings_menu and FlexRecorder's prefsmenu: ask-to-quit-on-escape, global volume fading, select output device, configure/preview voice, master volume, and mute audio/speech and pause when the window is unfocused.
- 2026-12-26: the output device is an embedded list on the Audio page (FlexRecorder style), not a button opening a separate chooser (StrideRush style).
- 2026-12-26: control order within any form tab or page is sliders, lists, checkboxes, buttons ([[feedback_form_control_order]]); no input boxes in this app.
- 2026-12-26: effect presets are stored at mpl/data/app/effects/<type>/<name>.mpf (.mpf, the dev's extension, not the source's .sif; a default.mpf per type is seeded), saved and loaded via savefuncts.nvgt (currently an empty stub) over savedata.nvgt.
