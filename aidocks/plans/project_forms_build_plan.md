---
name: project_forms_build_plan
description: The 2.8 build plan, rebuild MusicPlayer around a non-visual audio_form with five tabs (Player, Library, Controls, Effects, Preferences), hybrid so the live hotkeys stay in a keyboard area, FlexRecorder-structured; the sections, the sub-sections for Effects and Preferences, and the settled per-tab design
metadata:
  type: project
---

Status: IN PROGRESS (2026-12-26). Target version 2.8. This is the actionable build plan for the forms rebuild; it supersedes the actionable parts of [[project_forms_exploration_plan]], which stays as background (toolkit survey, the hybrid rationale, the effect_space evaluation). Sections 1, 2 and 3 are built: Section 1 (form shell plus Player tab) as 1a then 1b, Section 2 (the Library tab, holding the "Music" tree), and Section 3 (the Controls tab, two-way-bound volume/pitch/pan sliders with reset buttons). Next is Section 4 (Effects). The dev commits each section, one go-ahead per section (and per sub-section for 4 and 5), docks last. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Scope
Rebuild the keyboard-only app into a non-visual audio_form (screen-reader and keyboard, no visuals or mouse) with five tabs (Player, Library, Controls, Effects, Preferences), keeping every current live key working. Hybrid: forms for browsable controls, live hotkeys preserved inside a keyboard-area control. The audio core (sound_pool musicpool/pool/spool, the artist/album/track helpers in musicfuncts, the volume/pan/pitch math) is unchanged; only the control surface is added on top ([[project_code_map]], [[project_audio_model]], [[project_controls]]).

## Settled design
- Toolkit: form.nvgt already ships everything needed (create_window, create_tab_panel/assign_to_tab, create_button, create_slider, create_list, create_tree_view with checkbox/tristate, assign_to_tree_node, ct_keyboard_area/create_keyboard_area, monitor()). No engine work.
- Structure (FlexRecorder-style): a "Category" tab panel holds the five tabs; left/right arrows switch tabs; Tab and Shift+Tab move focus between the tab panel and the current tab's controls. Model: [[reference_flexrecorder]] (its show_recording loop with a do_build rebuild flag).
- One changelog entry per tab: five entries for 2.8, written in the docks section.
- Control order within any tab or page: inputs, then sliders, then lists, then checkboxes, then buttons ([[feedback_form_control_order]]); this app has no inputs, so it is sliders, lists, checkboxes, buttons.
- Preferences apply instantly (no Save/Cancel button); persistence is quiet via savedata.

## The five tabs (order fixed)
1. Player (renamed from "Now Playing"): on the Player tab, in Tab order, the keyboard area then the "playing" tree. The keyboard area (ct_keyboard_area) carries ALL of today's live keys (play/pause, seek, restart, the artist/album/track ladder, G/R/O shuffle, the Slash/Semicolon/Apostrophe readouts, volume/pan/pitch, lock, and A-B loop later) and suspends the form's own Enter/Tab so raw keys reach the app. The "playing" tree (1b) holds the frequently-used actions.
2. Library: its own tab holding the full "Music" tree. Artist nodes, album children, track leaves (matching artisttype/albumtype/tracktype, [[project_sound_layout]]); each track leaf's id is "artist|album|file". Enter or Space on a track leaf plays it via play_track(); opens focused on the currently playing track; browse-only. Built in full (about 2357 nodes), which proved instant at 2313 tracks, so no lazy-load.
3. Controls: volume (-50..0), pitch (semitones -24..+24) and pan (-50..50) sliders with reset buttons, two-way bound to the live values so slider and key stay in sync. The pitch slider reads/writes semitones (converting to and from musicpitch) to keep values semitone-exact.
4. Effects: one effect at a time (stacking declined by the dev), with presets. Sub-sections below.
5. Preferences: a treebook (the foobar-style nested tree, formtree_book_nested pattern): an outer Sections tree whose nodes reveal per-category pages via assign_to_tree_node. Settings apply instantly. Six categories: General, Audio, Feedback, Playback, Speech, Window. Navigation and per-category controls are detailed in the "Preferences treebook" section below. Sub-sections below.

## Build sections (6; docks last)
- Section 1: form shell plus Player tab. DONE (2026-12-26), built as 1a then 1b. 1a: the audio_form window (global f), the Category tab panel (Player only for now), a keyboard area carrying all the live keys, and Tab/Shift+Tab focus cycling with left/right tab switching; musplay() was split into start_playback() and handle_player_keys(), and the form lives in show_player() (menus/menu.nvgt), called from main() in place of show_window+musplay. 1b: a "playing" tree on the Player tab after the keyboard area, top nodes previous, play/pause (label flips with the state), next, rewind, restart, fast forward, shuffle, with previous/next/shuffle each expanding to artist/album/track and rewind/restart/fast forward the seek leaves (rewind and fast forward added 2026-12-27); every leaf calls a shared act_* helper (musicfuncts.nvgt) that the keys use too, so a leaf, its key and the former buttons all route through one path with the same feedback sound. The app behaves exactly as before, now inside a form.
- Section 2: Library tab. DONE (2026-12-26). Its own "Library" tab holding the full "Music" tree (artist/album/track) built up front; Enter/Space plays the focused track via play_track() (musicfuncts.nvgt); opens on the current track; track leaves carry "artist|album|file" ids; artist and album parents are non-activatable. Full build was instant at 2313 tracks, so lazy-load was dropped.
- Section 3: Controls tab. DONE (2026-12-26). Volume (-50..0), pitch (semitones -24..+24, kept semitone-exact) and pan (-50..50) sliders, two-way bound to musicvolume/musicpitch/musicpan (a focused slider drives its value and the playing track, otherwise it follows the keys), then reset buttons reusing reset_volume/reset_pitch/reset_pan.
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
- Lock and exit under forms: RESOLVED in Section 1. The form has no cancel button, so it does not consume Escape; the app's escape exit prompt runs inside handle_player_keys() while the keyboard area is focused. The Y lock works the same way, since handle_player_keys only runs while the keyboard area is focused. ([[project_globals_flags]], [[project_controls]])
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
- 2026-12-26: Section 1 built as 1a (form shell plus the Player keyboard area) then 1b (the Player "playing" tree). 1b first used eleven buttons, then the dev replaced them with the tree (Option A: one tree, previous/next/shuffle expandable plus play/pause and restart as leaves). The act_* helpers in musicfuncts.nvgt are the shared path for the keys and the tree. Top-node order at 1b was previous, play/pause, next, restart, shuffle (rewind and fast forward added later, see the 2026-12-27 entry).
- 2026-12-26: Section 2 built, the Library as its own tab holding the full "Music" tree. Enter/Space plays the focused track via play_track(); leaf ids are "artist|album|file"; full build chosen over lazy-load after it proved instant at 2313 tracks. (The dev briefly folded the Music tree into the Player tab to dodge tree-vs-tab key friction, then made it a separate Library tab again so each tab keeps its own changelog entry. The friction itself: the Music tree owns Left/Right/Space/Enter, so track transport can't be repurposed there and stays in the keyboard area.)
- 2026-12-26: Section 3 built, the Controls tab. Volume/pitch/pan sliders with reset buttons; the pitch slider is in semitones (-24..+24) converting to and from musicpitch so values stay semitone-exact; two-way bound (the focused slider writes its value, otherwise it follows the live value) so the sliders and keyboard keys never fight; reset buttons reuse reset_volume/reset_pitch/reset_pan.
- 2026-12-27: added rewind and fast forward (the Alt+Left/Right seek) as leaves in the playing tree, rewind before restart and fast forward after, via new shared helpers act_seek_back/act_seek_forward that the Alt keys now call too. seek.ogg was renamed to skip.ogg (the fast-forward sound). The playing-tree top-node order is now previous, play/pause, next, rewind, restart, fast forward, shuffle.
