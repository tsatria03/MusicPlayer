---
name: project_track_end_plan
description: PLANNED (2026-12-29, not built): the track-end behaviour setting, an eleven-item Playback list "When a track ends" (Repeat track/album/artist/library, Shuffle album/artist/library, Stop after track/album/artist/library), default Repeat the track. Gapless repeat via the engine loop, silent auto-advance, a Stop boundary announces "X finished". Also realigns the G/R/O shuffle keys to random-track-in-album/artist/library (R and O redefined, G unchanged), sharing the mode helpers. Sections: 1 setting, 2 mechanism (split 2a foundation+Repeat, 2b Stop, 2c Shuffle+keys, 2d mid-track re-apply), 3 docks. Closes the last deferred roadmap/todo item.
metadata:
  type: project
---

# Track-end behaviour ("When a track ends")

The last deferred todo item. Informed by an external reference player we examined (its end-of-track handling and repeat/random/stop modes).

## Decisions, settled with the dev 2026-12-29
- The control is a Playback-category list, "When a track ends," with eleven items in this order, default the first (Repeat the track). Labels exactly:
  Repeat the track / Repeat the album / Repeat the artist / Repeat the library / Shuffle the album / Shuffle the artist / Shuffle the library / Stop after the track / Stop after the album / Stop after the artist / Stop after the library.
- Families: Repeat = keep playing in order, wrapping at the end of its scope. Shuffle = keep playing, a random track within its scope each time (endless, may repeat tracks; the "shuffle once then stop" idea was considered and dropped). Stop = play in order and stop at the end of its scope.
- B: every automatic track change is silent (no blip, no spoken track name), including the Shuffle modes.
- C: Repeat the track stays gapless via the engine loop (today's behaviour); all other modes play non-looping so the track can end. A change to the setting takes effect on the currently playing track right away, not only the next one.
- D: when a Stop mode reaches its boundary and playback stops, speak the scope plus "finished": "track finished" / "album finished" / "artist finished" / "library finished". Nothing else is spoken automatically.
- The list carries an Alt+H accelerator (free letter, sits in "When a track ends"), matching the Seek amount list's Alt+K.
- The three on-demand shuffle keys (and their Actions-tab leaves) are realigned to match the Shuffle modes, reusing the same helpers: G stays a random track in the current album (Shuffle the album); R is redefined to a random track anywhere in the current artist (Shuffle the artist); O is redefined to a random track anywhere in the library (Shuffle the library). This replaces the old R (jump to a random album's first track) and O (jump to a random artist's first track); those folder-level jumps are dropped, since they shuffled the folder, not a track. Only R and O change; G is unchanged.

## The setting
`int trackend` in dec.nvgt, default 0, values 0-10 in the list order above (0 Repeat track ... 10 Stop library). Persisted in settings.plr via readpreffs/writepreffs. The list is two-way synced by change-detection like the Seek amount list (shadow var, set_list_position on reload). Default 0 is exactly today's behaviour, so nothing changes until the listener picks a mode.

## How playback changes
Today all five play points use play_stationary(..., true) (gapless engine loop): start_playback (music.nvgt) and shuffle_current / change_album / change_artist / play_track (musicfuncts.nvgt). Only Repeat the track keeps looping; every other mode must play non-looping so the track reaches its end and the detector can act.
- A helper `bool loop_current_track()` returns `trackend==0`; the five play calls use it in place of the literal true.
- Mid-track responsiveness (Decision C): when trackend changes and the change crosses the loop boundary (into or out of Repeat the track), re-issue the current track at its current position with the correct loop flag (play_stationary_extended with offset = current position), so the switch is immediate; switches among the non-looping modes need no re-issue, the new behaviour simply applies at the next track end. VALIDATE the offset re-play (its position unit and seamlessness) in Section 2; if unreliable, fall back to "applies at the next track end / track change."

## End detection (per frame in show_player's loop, beside enforce_abloop)
Only when trackend != 0 and no A-B loop is active (abloopactive==0). A-B loop takes precedence for free: a looping A-B region never reaches the track end. Finished is read from the pool's own state: the slot is not paused (musicpool.items[musicslot].paused == false) and the track is no longer playing/active, confirmed by position having reached length; guard with a was-playing latch so it cannot fire before a track starts. The exact predicate is confirmed on the first Section 2 test, built on items.paused + sound_is_active + position vs get_sound_length.

## Dispatch on finish
- Repeat album/artist/library: advance one track in order within the scope; if that hits the scope's end, wrap to the scope's first track and keep going.
- Shuffle album/artist/library: play a random track within the scope (album reuses shuffle_current(3); artist and library use new helpers).
- Stop after the track: do nothing, speak "track finished".
- Stop after album/artist/library: advance one track in order within the scope; before the scope end keep going; at the scope end, stop and speak "<scope> finished".
All automatic plays are silent; the only automatic speech is the Stop "finished" announcements.

## New helpers (Section 2, musicfuncts.nvgt)
- advance_in_order(scope) for album/artist/library: move to the next track in playback order (tracks within an album, then next album within the artist, then next artist within the library), reporting whether it advanced or hit the scope boundary. Shared by the Repeat family (wrap at the boundary) and the Stop family (stop at the boundary). Like get_new_track/album/artist but non-wrapping with a boundary report.
- play_random_in_artist() and play_random_in_library(): pick a random track from anywhere in the artist / in the library (a random album, and for library a random artist, then a random track). These back both the Shuffle-artist/library modes and the redefined R and O keys. Album shuffle (the G key and Shuffle the album) reuses shuffle_current(3).
All plays go through the non-looping path and clear the A-B loop on change (shuffle_current/change_* already call clear_abloop_silent).

## Sections (commit the plan first, then one section per commit; docks last)
- Section 1 - the setting (DONE and passed, dev confirmed 2026-12-29): trackend (dec.nvgt), persistence (savefuncts.nvgt), the "When a track ends" Playback list with Alt+H and two-way sync + reload resync (menu.nvgt). Testable: the list shows the eleven items in order, persists on Save, reverts on reload. No playback change yet (default = today).
- Section 2a - foundation and the Repeat family (DONE and passed, dev confirmed 2026-12-30; the end-detection predicate works, sound_is_playing flips to false when a non-looping track finishes, so no position/length fallback was needed): loop_current_track() (returns trackend==0) and switch the five play calls (start_playback, shuffle_current, change_album, change_artist, play_track) to use it, so every mode but Repeat-the-track plays non-looping; the per-frame end-detector in show_player's loop (beside enforce_abloop, only when trackend != 0 and no A-B loop); and advance_in_order(scope) for album/artist/library with wrap-at-boundary, driving Repeat the album/artist/library. Validate the end-detection predicate here. Test: each Repeat mode advances and wraps at its scope; Repeat-the-track still loops gaplessly; nothing misfires while paused.
- Section 2b - the Stop family: reuse advance_in_order but stop at the scope boundary, with the "track/album/artist/library finished" announcements (Stop-after-the-track stops and announces at once). Test each Stop mode.
- Section 2c - the Shuffle family and the G/R/O realignment: play_random_in_artist() and play_random_in_library() (album reuses shuffle_current(3)) driving the three Shuffle modes; then rename act_shuffle_track/album/artist to act_shuffle_album/artist/library and re-body them so G is a random track in the album (unchanged behaviour), R a random track in the artist, O a random track in the library, updating the key handlers (music.nvgt) and the Actions-tab leaf ids, labels and dispatch (menu.nvgt). Test the Shuffle modes and the new R and O.
- Section 2d - the mid-track re-apply: a setting change takes effect on the currently playing track at once, via an offset re-play into and out of Repeat-the-track (the only loop-state change). Validate the offset re-play here; if it is glitchy, fall back to applying at the next track end, without disturbing 2a-2c. Test: switch modes mid-song, both into and out of Repeat the track. Confirmed bug this fixes (dev hit it 2026-12-30): with a non-looping track playing (e.g. Repeat the album), switching the setting to Repeat the track mid-track leaves that track still non-looping, so at its end the detector (which is off for trackend 0) neither loops nor advances it and it goes silent; the re-apply must set the current track looping on that switch. Also fold in here a robustness fix: make act_play_pause restart an ended/stopped track, not only resume a paused one, so Space is always a way back (today resume_sound no-ops on an ended track, giving a blip but silence); this also recovers the Stop modes.
- Section 3 - docks and memory: changelog entries (block is near the cap, confirm the count) for the track-end setting and for the redefined R and O shuffle keys; the readme Playback setting and the readme/controls key list for G/R/O; move the todo item to finished (the last unfinished one); update project_feature_map, project_globals_flags, project_controls (the G/R/O remap) and project_roadmap (this empties the deferred list).

## Notes
- Volume/pan/pitch and session.plr are untouched; trackend is a settings.plr preference. The start-random setting and session resume interact cleanly: whatever track the app opens on just plays under the current mode.
- A single-track album/artist is a natural edge: in-order advance hits the boundary immediately (Repeat wraps to the same track, Stop stops, Shuffle re-picks the same track).
- Cadence and docks timing per [[feedback_plan_commit_cadence]] and [[feedback_docks_section_last]]; version_history refreshes at block close per [[project_version_history]], but the roadmap's deferred list is emptied by this feature and is updated in Section 3.
