# MusicPlayer memory index

The [[name]] links across these memories resolve to aidocks/general/<name>.md or aidocks/plans/<name>.md. Add a one-line pointer here for every new memory. "Memory" always means this aidocks/ folder ([[feedback_memory_folder_layout]]).

## Project
- [Overview](general/project_overview.md) — accessible, audio-only music player in legacy NVGT; code in src/, assets in mpl/, launched by mpl/mpl.py against C:\nvgt; offline, single instance; a six-tab audio_form (Library/Player/Actions/Controls/Effects/Preferences; Actions tab and Library-first order new in 3.0); version 3.0; aidocks created 2026-12-25
- [Code map](general/project_code_map.md) — entry mpl.nvgt, the includes.nvgt glob chain, deps (ported engine, incl. virtual_dialogs) vs functions (extrafuncts, savefuncts, musicfuncts) vs globals (dec, decpool, music, controls, effects, focus) vs menus
- [Launcher and the cwd trick](general/project_launcher_and_cwd.md) — mpl.py runs src with cwd=mpl/ so data paths resolve under mpl/ and #include under src/; syncs version.txt into version.nvgt; captures compile errors to mpl/errors.txt
- [Audio model](general/project_audio_model.md) — three pools (musicpool, feedbackpool, spool), mixer-per-pool DSP effects (effects.nvgt), volume/pan/pitch ranges and the semitone pitch math, fade-out on exit
- [Controls](general/project_controls.md) — the full key map (plain keys, the artist/album/track arrow ladder, the G/R/O shuffle keys, the A-to-B loop keys, Alt/Ctrl/Shift combos), the per-key feedback flags, and the Y keyboard lock
- [Globals and flags](general/project_globals_flags.md) — dec.nvgt state, the int-as-boolean toggle flags, and how the Y lock flips them all (so a new control is a two-place edit)
- [Sound layout](general/project_sound_layout.md) — mpl/sounds/app/music/artists/<artist>/<album>/music*.ext is the gitignored, unshipped user library; sounds/main/ui and misc are the shipped UI/feedback sounds; natural-number track sort
- [Build pipeline](general/project_build_pipeline.md) — build/ tools (tools.py/.bat/.ini, site_updater.ps1, version.txt), app MusicPlayer, password TrackPlayer, portable 7z, assets shipped loose with an empty music folder; releases/, lib/ and music gitignored
- [Version history](general/project_version_history.md) — the 1.0 to 2.9 arc; mpl/docks/changelog.txt is the player-facing source of truth; read it before changing a feature
- [Feature map](general/project_feature_map.md) — what the app does today (the six tabs incl. the new Actions tab, playback and the A-to-B loop, artist/album/track navigation, volume/pan/pitch, effects, preferences incl. the 2.9 Feedback category, feedback toggles, announcements, lock, exit)
- [Roadmap](general/project_roadmap.md) — 2.9 closed (settings/session batch shipped), 3.0 the live block (Actions tab, Library-first, Speech announcements, typable sliders, settings save/reload, feedback reorg); only two Playback todo settings still deferred: start-on-last-track vs random, and track-end behavior (dev, 2026-12-29)
- [Declined suggestions](general/project_declined_suggestions.md) — feature ideas Claude offered that the dev chose not to take (sleep timer, independent speed/tempo, type-to-find search); do not re-suggest unless the dev raises them

## Reference
- [StrideRush sibling project](general/reference_striderush.md) — games/StrideRush, the dev's NVGT game this project's conventions and ported code come from; read only
- [FlexRecorder reference](general/reference_flexrecorder.md) — apps/FlexRecorder, the dev's sibling NVGT app that uses audio forms well; read-only model for the forms exploration (audio_form + tab panels + monitor loop + savedata)
- [NVGT / AngelScript gotchas](general/project_nvgt_gotchas.md) — braceless if, reserved words, while(true) trailing return, star-slash in block comments, read a key once per frame, min/max/clamp are game-defined; fuller set in StrideRush

## Feedback: how the dev wants me to work
- [Memory folder layout](general/feedback_memory_folder_layout.md) — memories go in aidocks/: general/ for topics, plans/ for feature plans; index is aidocks/memory.md; CRLF
- [Changelog rules](general/feedback_changelog_rules.md) — mpl/docks/changelog.txt, New in X. headers, newest on top, no version numbers in entries, Added / Made it so ... now / Fixed a bug where / Removed; bump version.txt per block
- [Line endings](general/feedback_line_endings.md) — keep CRLF on .nvgt/.py/.txt/.bat/.ps1/.md/.ini; create new files CRLF, never normalize the tree or use sed -i
- [Commits and version](general/feedback_commits_and_version.md) — build/version.txt is the one version source (never hand-edit version.nvgt); commit only when asked, in the dev's style, co-author line allowed
- [Working style](general/feedback_working_style.md) — confirm before implementing, one question at a time with a recommendation, describe don't paste code, end editing turns with a files-changed list, don't flag the flat indentation
- [Multi-line comment style](general/feedback_multiline_comment_style.md) — long or multi-line code comments are one /* */ block, not stacked // lines (dev, 2026-12-26); single-line and inline // are fine
- [Form control order](general/feedback_form_control_order.md) — in an audio_form tab/page, order controls as inputs, lists, sliders, checkboxes, buttons, buttons always last (SimpleFighter convention, dev 2026-12-27, corrects the earlier sliders-before-lists note); this app has no inputs, so lists, sliders, checkboxes, buttons
- [Record on pass](general/feedback_record_on_pass.md) — when the dev confirms a pass for a plan's section/sub-section, record it in the plan and refresh stale memory that same turn, unasked; a bare "pass" with no plan context does not count (dev, 2026-12-27)
- [Dev runs and builds](general/feedback_dev_runs_and_builds.md) — only the dev runs mpl.py and builds with tools.py (dev, 2026-12-25); Claude edits, the dev relaunches
- [Check the git log](general/feedback_check_git_log.md) — always check git log for commits before acting (dev, 2026-12-25); the opening git status snapshot goes stale, and the dev commits on their own
- [Ask in chat](general/feedback_ask_in_chat.md) — always ask questions in plain chat text, never the multiple-choice picker (dev, 2026-12-25)
- [Todo list dock](general/feedback_todo_list.md) — mpl/docks/todo list.txt is a player-facing todo (added 2026-12-25, like StrideRush's); player-facing only, unfinished/finished sections, keep the exact empty-placeholder line, no version numbers
- [Keep the readme in sync](general/feedback_keep_readme_in_sync.md) — when a change adds something player-facing (key, tab, setting, effect), update mpl/docks/readme.txt to match, in the docks section (dev, 2026-12-27)
- [Docks section is last](general/feedback_docks_section_last.md) — in a multi-section build the docks section (changelog, readme, todo) is always the last section (dev, 2026-12-25); code sections come first and touch no docks
- [Test steps one at a time](general/feedback_test_steps.md) — verify a section with numbered "Test x of y" steps, one per message, action plus expected result, ask if it passed and wait (dev, 2026-12-26)
- [Record means memory only](general/feedback_record_means_memory.md) — "record it" = write aidocks memory only; don't also touch docks/version or start the next step until the dev commits (dev, 2026-12-29)
- [Plan and section commit cadence](general/feedback_plan_commit_cadence.md) — let the dev commit a written plan before section 1, and commit each section before the next starts (dev, 2026-12-29)

## Plans
- [Artist support](plans/project_artist_support_plan.md) — COMPLETE (2026-12-26, shipped in 2.7): grouped the library under artists (artist/album/track), the arrow ladder, G/R/O shuffle, Slash/Semicolon/Apostrophe readouts; live key map in [[project_controls]]
- [Forms prerequisites](plans/project_forms_prereqs_plan.md) — COMPLETE (2026-12-26): todo items 1 and 2 done (removed the pre-configured Tab/Enter/Backspace shuffle keys; made escape work while the keys are locked); the prerequisites for the forms work
- [A-to-B loop plan](plans/project_ab_loop_plan.md) — PLANNED (2026-12-27), the next feature: mark A and B in a track and loop between them; keys dash/equals/backspace, a playing-tree node, poll-and-seek mechanism; not built
- [Forms build plan](plans/project_forms_build_plan.md) — DRAFT (2026-12-26): the 2.8 forms rebuild, five tabs (Player, Library, Controls, Effects, Preferences), hybrid, FlexRecorder-structured; six build sections (Effects and Preferences sub-sectioned), docks last; the actionable plan
- [Forms exploration](plans/project_forms_exploration_plan.md) — SUPERSEDED (2026-12-26) by the build plan for actionable work; kept as background: the audio-forms toolkit survey, the hybrid rationale, and the effect_space evaluation
- [Code findings fixes](plans/project_code_findings_plan.md) — COMPLETE (2026-12-26): fixed review findings 1-6 and 8 (7 done by dev) across six sections: reset-condition tautologies, Alt-key guards, central lock gate, shuffle helper, vestigial-flag cleanup, and the 2.7 changelog block
- [Settings save/reload plan](plans/project_settings_save_reload_plan.md) — PLANNED (2026-12-29, not built): give the Preferences settings a manual save (Shift+S) and reload (Shift+L) like the session's, plus a Reload settings button; reload re-reads settings.plr and resyncs every Preferences control; four sections (three code, one docks)
- [Feedback category reorg plan](plans/project_feedback_reorg_plan.md) — PLANNED (2026-12-29, not built): dissolve the Preferences Feedback category, adjustment sounds to General, playback sounds to Playback, shuffle merged into playback and the backslash key removed; five code sections plus docks, one commit each
- [Remember state plan](plans/project_remember_state_plan.md) — auto-save COMPLETE (2026-12-28, shipped in 2.9): persist live session state in session.plr (sd) separate from settings.plr; resume artist/album/track, volume/pan/pitch, and the active effect at launch (graceful fallback); the Effects preset list opens on "custom". Stores renamed from app.plr/options.plr (shipped); manual save/reload conversion (Control+S / Control+L, plus "reload session"/"save session" tree leaves) DONE and PASSED, docks/memory done 2026-12-28
