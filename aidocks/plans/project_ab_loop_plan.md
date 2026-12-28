---
name: project_ab_loop_plan
description: Plan for the A-to-B loop feature, mark a start (A) and end (B) in the current track and loop between them; keys dash/equals/backspace, a playing-tree node, speech, and the seek-based mechanism (designed with the dev 2026-12-27)
metadata:
  type: project
---

Status: DONE (2026-12-27). Code built and passed, and docks complete. The A-to-B loop shipped as part of the 2.8 block, not a new version: the dev added it there since the block still had room. Docks done: a changelog entry at the top of the 2.8 block, the readme gained the loop keys and the A B loop tree node, and the todo item moved to the top of Finished. The first feature built after the main 2.8 forms rebuild ([[project_roadmap]]). The dev runs and builds ([[feedback_dev_runs_and_builds]]).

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
- Backspace: speak the loop range without changing it. (Backspace is free since the pre-configured shuffle keys, including backspace, were removed in 2.7.)
- Shift plus dash: shrink the loop, move B one seek-step earlier, never crossing A.
- Shift plus equals: grow the loop, move B one seek-step later, capped at the track length. This is the only way to extend B past where the looping playhead can reach, which plain equals cannot do.
- Shift plus backspace: clear the loop.
The step is SEEK_AMOUNT (one second, the seek step). The plain dash/equals/backspace handlers guard on !shift_is_down() so shift cleanly splits each key, the same guard pattern the arrow keys use for shift and control.

Playing tree: an "A B loop" node on the Player tab's playing tree, placed just before the shuffle node (dev, 2026-12-27; it had briefly sat first, ahead of "previous"), with five leaves, clear last: "set A loop", "set B loop", "lengthen loop", "shorten loop", "clear AB loop". They dispatch to the same act_* helpers the keys use (set A / clear / set B, grow, shrink; the established shared-path pattern, [[project_controls]]). The backspace readout stays keyboard-only.

## Shared helpers (musicfuncts.nvgt, act_* pattern)
- act_abloop_set_a(): if playing, abloopstart = position; speak "loop A set to " + format_time(position).
- act_abloop_set_b(): if abloopstart < 0, speak "set loop A first"; else if position <= abloopstart, speak "loop B must come after loop A"; else abloopend = position, abloopactive = 1, speak "loop B set to " + format_time(position).
- act_abloop_clear(): if abloopactive == 1, reset abloopstart/abloopend/abloopactive and speak "loop cleared"; otherwise reset them anyway (clearing any half-set A) and speak "no loop to clear". Used by both the shift plus backspace key and the tree's clear leaf, so both report the no-loop case.
- enforce_abloop(): if abloopactive == 1 and the track is playing and position >= abloopend, seek(abloopstart). Called every frame from show_player's loop (not from handle_player_keys, so the loop keeps running on any tab).
- act_abloop_grow(): if a loop is active and playing, abloopend = min(track length, abloopend + SEEK_AMOUNT); speak "loop B " + format_time(abloopend). No loop: "no loop set".
- act_abloop_shrink(): if a loop is active, move abloopend one SEEK_AMOUNT earlier but only while it stays above A; speak "loop B " + format_time(abloopend). No loop: "no loop set".
- act_abloop_announce(): if a loop is active, speak "looping from " + format_time(A) + " to " + format_time(B); else "no loop set".

## Speech (always spoken, not gated by the readout toggles, like "effects on" and "keys locked")
- Set A: "loop A set to <time>".
- Set B: "loop B set to <time>".
- Clear, with an active loop: "loop cleared".
- Clear, with no active loop: "no loop to clear" (from both the shift plus backspace key and the tree's clear leaf).
- Set-B errors: "set loop A first"; "loop B must come after loop A".
- Grow and shrink (shift equals / shift dash): "loop B <time>", the moved end only.
- Announce (plain backspace): "looping from <A time> to <B time>".
- Adjusting or announcing with no active loop: "no loop set".
Timestamps use format_time (the same M:SS the Alt+L readout uses).

## Clearing
Shift plus backspace (or the tree's clear leaf) clears the loop and both points. A track change, shuffle, or any new track clears it silently too, because the points only make sense for the track they were set in; reset abloopstart/abloopend/abloopactive in shuffle_current / change_album / change_artist / play_track.

## Build order (code first, docks last)
1. Globals + the act_* helpers + enforce_abloop (dec.nvgt, musicfuncts.nvgt).
2. Wire the three keys in handle_player_keys (music.nvgt), after the applock gate; call enforce_abloop each frame in show_player's loop (menu.nvgt).
3. The "A B loop" node and its three leaves in the playing tree (menu.nvgt), dispatching to the act_* helpers.
4. Clear-on-track-change in the change helpers.
5. Docks last ([[feedback_docks_section_last]]): a changelog entry, the readme update (new keys in the command list and the new playing-tree node, per [[feedback_keep_readme_in_sync]]), and move the A-to-B loop item from Unfinished to Finished in the todo list. Confirm the version with the dev then.

## Decisions log
- 2026-12-27: designed with the dev. Keys dash (set A), equals (set B and loop), backspace (clear), chosen over mnemonic Alt+A/Alt+B (which would have needed guards on the plain A and B keys) and over comma/period. Backspace says "loop cleared". A playing-tree node mirrors the keys. The loop is poll-and-seek (position reaches B, seek to A), silent on each pass. Announcements always speak. Version left to confirm at build time.
- 2026-12-27: wording and tree refinements from the dev. The set announcements are "loop A set to X" and "loop B set to X" (not "point ..."), and the error and "no loop" messages use the same loop A / loop B wording. The playing-tree leaves are "set A loop", "clear AB loop", "set B loop", in that order. Clearing when no loop is active speaks "no loop to clear", from both the backspace key and the tree's clear leaf.
- 2026-12-27: added shift adjustments for resizing a loop, after the dev asked how to lengthen or shorten one. The plain keys can only shrink a loop (set an earlier B at the trapped playhead) and never grow it, because the loop keeps the playhead inside A..B. So: shift plus equals grows B by a SEEK_AMOUNT step (capped at track length), shift plus dash shrinks B by a step (never crossing A), and shift plus backspace speaks "looping from A to B" (or "no loop set"). New helpers act_abloop_grow / act_abloop_shrink / act_abloop_announce; the plain dash/equals/backspace handlers now guard on !shift_is_down() so shift splits each key.
- 2026-12-27: fixed and extended after testing. The shift keys did nothing at first because the plain and shift checks each called key_pressed on the same key, and key_pressed reports true only on its first read per frame (the read-a-key-once rule), so the plain check swallowed the press; now each of dash/equals/backspace is read once into a local and the shift and non-shift branches test it. The dev then moved the A B loop node to the FIRST position in the playing tree (before "previous"), and the grow and shrink actions were added to that node as "lengthen loop" and "shorten loop" leaves (so only the shift+backspace readout is keyboard-only now).
- 2026-12-27: code built and all tests passed. The A B loop node is first in the playing tree with leaves set A loop, set B loop, lengthen loop, shorten loop, clear AB loop (clear last, per the dev). Code complete; docks (changelog, readme, todo) pending the dev's go-ahead, version to confirm then.
- 2026-12-27: docks done, feature complete and shipped in 2.8 (the dev chose to add it to the 2.8 block rather than open a new version, since the block had room). Changelog entry at the top of the 2.8 block; readme gained the loop keys (dash/equals/backspace plus their shift forms) and the A B loop node in the playing list; the todo A-to-B loop item moved to the top of Finished. No version bump.
- 2026-12-27: moved the A B loop node from the front of the playing tree (where it had briefly sat, ahead of "previous") to just before the shuffle node, at the dev's request.
- 2026-12-27: swapped the backspace behavior at the dev's request. Plain backspace now speaks the loop range (the announce helper) and shift plus backspace now clears the loop; the two branches in handle_player_keys were switched, and the comment, readme and controls memory updated. The changelog 2.8 A-to-B loop entry names no specific key, so it needed no change.
