---
name: project_ab_loop_plan
description: Plan for the A-to-B loop feature, mark a start (A) and end (B) in the current track and loop between them; keys dash/equals/backspace, a playing-tree node, speech, and the seek-based mechanism (designed with the dev 2026-12-27)
metadata:
  type: project
---

Status: PLANNED (2026-12-27), not built. The next feature after the 2.8 forms rebuild ([[project_roadmap]]). Target version: to confirm at build time. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Scope
An A-to-B loop on the currently playing track: the listener marks a start point (A) and an end point (B), and the music repeats between them until cleared. Single loop per track; cleared automatically when the track changes.

## Mechanism (no engine work)
The playing sound is musicpool.items[musicslot].handle, with .position and .length in milliseconds and a .seek(ms) call (the same API act_restart and act_seek_* already use). The loop is enforced by polling: every frame, while the loop is active and the track is playing, if .position has reached B, seek back to A. show_player's frame loop already runs each tick and already reads .position, so an enforce step costs nothing new. The snap from B back to A is silent (no speech or sound), so playback is seamless.

## State (globals, dec.nvgt)
- abloopstart (float, ms, -1 when unset)
- abloopend (float, ms, -1 when unset)
- abloopactive (int, 1 while looping, 0 otherwise)

## Controls (dev-picked 2026-12-27)
Live keys, in the Player tab's keyboard area (placed after the applock gate in handle_player_keys so the lock covers them automatically):
- Dash (minus): set point A to the current position.
- Equals: set point B to the current position and start the loop.
- Backspace: clear the loop. (Backspace is free since the pre-configured shuffle keys, including backspace, were removed in 2.7.)

Playing tree: an "A B loop" node on the Player tab's playing tree with three leaves, in this order as the dev specified: "set A loop", "clear AB loop", "set B loop". They dispatch to the same act_* helpers the keys use (the established shared-path pattern, [[project_controls]]).

## Shared helpers (musicfuncts.nvgt, act_* pattern)
- act_abloop_set_a(): if playing, abloopstart = position; speak "loop A set to " + format_time(position).
- act_abloop_set_b(): if abloopstart < 0, speak "set loop A first"; else if position <= abloopstart, speak "loop B must come after loop A"; else abloopend = position, abloopactive = 1, speak "loop B set to " + format_time(position).
- act_abloop_clear(): if abloopactive == 1, reset abloopstart/abloopend/abloopactive and speak "loop cleared"; otherwise reset them anyway (clearing any half-set A) and speak "no loop to clear". Used by both the backspace key and the tree's clear leaf, so both report the no-loop case.
- enforce_abloop(): if abloopactive == 1 and the track is playing and position >= abloopend, seek(abloopstart). Called every frame from show_player's loop (not from handle_player_keys, so the loop keeps running on any tab).

## Speech (always spoken, not gated by the readout toggles, like "effects on" and "keys locked")
- Set A: "loop A set to <time>".
- Set B: "loop B set to <time>".
- Clear, with an active loop: "loop cleared".
- Clear, with no active loop: "no loop to clear" (from both the backspace key and the tree's clear leaf).
- Set-B errors: "set loop A first"; "loop B must come after loop A".
Timestamps use format_time (the same M:SS the Alt+L readout uses).

## Clearing
Backspace (or the tree's clear leaf) clears the loop and both points. A track change, shuffle, or any new track clears it silently too, because the points only make sense for the track they were set in; reset abloopstart/abloopend/abloopactive in shuffle_current / change_album / change_artist / play_track.

## Build order (code first, docks last)
1. Globals + the act_* helpers + enforce_abloop (dec.nvgt, musicfuncts.nvgt).
2. Wire the three keys in handle_player_keys (music.nvgt), after the applock gate; call enforce_abloop each frame in show_player's loop (menu.nvgt).
3. The "A B loop" node and its three leaves in the playing tree (menu.nvgt), dispatching to the act_* helpers.
4. Clear-on-track-change in the change helpers.
5. Docks last ([[feedback_docks_section_last]]): a changelog entry, the readme update (new keys in the command list and the new playing-tree node, per [[feedback_keep_readme_in_sync]]), and move the A-to-B loop item from Unfinished to Finished in the todo list. Confirm the version with the dev then.

## Decisions log
- 2026-12-27: designed with the dev. Keys dash (set A), equals (set B and loop), backspace (clear), chosen over mnemonic Alt+A/Alt+B (which would have needed guards on the plain A and B keys) and over comma/period. Backspace says "loop cleared". A playing-tree node mirrors the keys. The loop is poll-and-seek (position reaches B, seek to A), silent on each pass. Announcements always speak. Version left to confirm at build time.
- 2026-12-27: wording and tree refinements from the dev. The set announcements are "loop A set to X" and "loop B set to X" (not "point ..."), and the error and "no loop" messages use the same loop A / loop B wording. The playing-tree leaves are "set A loop", "clear AB loop", "set B loop", in that order. Clearing when no loop is active speaks "no loop to clear", from both the backspace key and the tree's clear leaf.
