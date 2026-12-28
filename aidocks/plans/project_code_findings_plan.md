---
name: project_code_findings_plan
description: COMPLETE and CLOSED 2026-12-26. Plan that fixed the code review findings 1-6 and 8 (finding 7, dead declarations, already done); covered reset-condition tautologies, Alt-key guards, the lock/toggle refactor, the shuffle helper, the pools shadow, and random-shuffle repeats, and shipped the 2.7 changelog block
metadata:
  type: project
---

Status: PLAN COMPLETE and CLOSED (2026-12-26). All six sections are built, tested and done; nothing outstanding. Per-section detail follows. Section 1 COMPLETE, built and verified (2026-12-26). Section 2 COMPLETE, built and verified (2026-12-26). Section 3 COMPLETE, built and verified (2026-12-26; dev tested the lock behavior and it passed). Section 4 COMPLETE, built and verified (2026-12-26; dev tested each shuffle and navigation key and it passed). Section 5 COMPLETE, built and verified (2026-12-26; dev ran all four test groups, adjust/reset, navigation/announce/pause/seek/reverb, the sound and timer toggles, and lock/escape, all passed): removed the 15 vestigial lock flags (volumeadjust, panadjust, pitchadjust, resetvolume, resetpan, resetpitch, trimkey, speakmuskey, resumekey, revkey, shufflekey, playsoundkey, paramsoundkey, shufflesoundkey, timekey) from dec.nvgt and their always-true checks in music.nvgt and effects.nvgt; confirmed no residual references. exitapp was also removed (dev approved, 2026-12-26), dropping its dead check in the escape handler, so 16 flags total are gone. Section 6 (docks) COMPLETE (2026-12-26): corrected all 17 existing changelog headers to the "New in X.Y." format, added a "New in 2.7." block with the two player-facing fix entries (lock/unlock no longer resets preferences; random shuffle no longer repeats the current track or folder), and bumped build/version.txt to 2.7; readme and todo list left unchanged by decision. ALL SECTIONS COMPLETE; the plan is finished (version.nvgt will sync to 2.7 on the dev's next launch). Build order: Section 1 as one go-ahead, then Sections 2, 3, 4, 5 each on their own go-ahead, then Section 6 (docks) last. Finding 7 (dead declarations find_sound, pausesound, resumesound) was fixed by the dev on 2026-12-25 and is out of scope here.

Section 1 changes made (2026-12-26): effects.nvgt reset_volume and reset_pan now use a plain else (tautology and dead resetvolume/resetpan guard removed; wording unchanged); decpool.nvgt initialize_sound_pools uses the module-global pools instead of a shadowing local; musicfuncts.nvgt get_new_album and get_new_track re-roll on direction 3 so a random shuffle never repeats the current album or track when more than one exists.

Section 1 tests (2026-12-26): Test 1 of 3 (reset messages and actual resets) PASSED. Test 2 of 3 (reverb still applies) PASSED. Test 3 of 3 (shuffle no repeat) PASSED. All Section 1 tests passed.

Section 2 tests (2026-12-26): Test 1 of 2 (Alt actions do not leak) PASSED. Test 2 of 2 (plain keys still work) PASSED. All Section 2 tests passed.

Source of the findings: the 2026-12-25 code review (see chat). This plan groups them into build sections, safe and isolated first, structural last. Each section is built only after a go-ahead ([[feedback_working_style]]). The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Proposed sections

### Section 1: localized low-risk fixes (findings 1, 6, 8)
- Finding 1, effects.nvgt reset_volume and reset_pan: replace the tautological else-if (musicvolume<=0 || musicvolume>=0 ..., and the 50 version in reset_pan) with a plain else that performs the reset. The callers already gate on resetvolume/resetpan, so the internal flag check is removed as dead. The "already reset" first branch and all spoken wording stay exactly as they are. reset_pitch is already correct and is left alone.
- Finding 6, decpool.nvgt initialize_sound_pools: remove the local sound_pool@[] pools that shadows the module global declared in reverb_space.nvgt, and iterate the global instead. Safe because main() calls initialize_reverb_pools() (which fills the global) before initialize_sound_pools().
- Finding 8, musicfuncts.nvgt get_new_album and get_new_track (moved here from extrafuncts.nvgt by the dev in commit e46b382, 2026-12-25): for direction 3 (random), when the list has more than one entry, re-roll until the chosen index differs from the current one, so a shuffle never lands on the album or track already playing. With one entry, behavior is unchanged.

### Section 2: consistent Alt-key guards (finding 2)
- music.nvgt: add the same !alt_is_down() guard the plain E handler already has to the plain L handler (reset volume) and the plain R handler (shuffle all folders), so Alt+L and Alt+R only ever do their Alt actions. This is correct whether or not key_repeating is one-shot; it removes the reliance on evaluation order.
- The pre-edit re-scan (2026-12-26) found the plain Left and Right arrow handlers (change music folder) have the same gap: they share their key with Alt+Left and Alt+Right (seek) and guard against Control and Shift but not Alt. The dev chose to guard all four (L, R, Left, Right) in this section, not just L and R ([[feedback_working_style]]). Done: !alt_is_down() added to all four handlers.

### Section 3: separate the keyboard lock from preferences (findings 3 and 4)
The root problem: the Y lock reuses the feature and preference flags as the lock mechanism, zeroing roughly two dozen of them and, on unlock, forcing them all back to on. This clobbers the user's sound and announce preferences, and it means every new control must be wired into both halves of the Y block or it stays live while locked.
- Recommended approach: gate the whole input section on a single applock check. Read Y every frame as now; when applock is set, skip all other handlers for that frame (so only unlock works, and Escape stays inert as today). The Y handler then only flips applock and plays the lock/unlock sound and speech; the big zero/restore blocks are deleted.
- This fixes finding 4 (a new control needs no lock wiring) and finding 3 (preferences are no longer disturbed by the lock, so the X and B toggles can keep inferring their state safely; a dedicated master flag per toggle becomes optional polish, not needed for correctness).
- The gate flags that existed only to drive the old lock become always-on dead checks after this change; removing them is deferred to Section 5 (dev, 2026-12-25).

### Section 4: shuffle helper extraction (finding 5)
- music.nvgt: extract the repeated destroy-current, set folder and track, play, update start values, play shuffle sound pattern into one small helper (or a couple of variants) used by the Tab, Enter, Backspace, R and G handlers and the folder-change handlers. Behavior must stay identical per key (Tab to 3dyw, Enter to gc, Backspace to stw, R new album and track, G new track in the same folder, Left/Right first track of the next folder). Pure refactor, no player-facing change.

### Section 5: remove the vestigial lock flags (follow-on to Section 3)
- music.nvgt and dec.nvgt: now that the central applock gate (Section 3) is in place, remove the gate flags that only ever stayed at 1 (volumeadjust, panadjust, pitchadjust, resetvolume, resetpan, resetpitch, trimkey, speakmuskey, resumekey, revkey, shufflekey, playsoundkey, paramsoundkey, shufflesoundkey, timekey) and drop their now-always-true "and <flag>==1" checks in the handlers. Keep the real preference flags (volsound, pansound, pitchsound, the four playback-sound flags, shufflefeedback, the three spoken readout flags, spokenvalues, timeadjust (later removed 2026-12-28 with the adjustment-timer toggle), reversfx). Deferred here by the dev (2026-12-25) to keep Section 3 low-risk; higher churn, so built and re-tested on its own.

### Section 6 (docks, always last): changelog and todo
Decide player-facing entries with the dev here, per [[feedback_changelog_rules]] (entries wait for the docks section). Likely only finding 8 (shuffle no longer repeats the current track or album) is player-facing enough for an entry; findings 1, 3, 4, 5, 6 are internal with no observable change, and finding 2 is a latent fix. If any entry is wanted it opens "New in 2.7." and bumps build/version.txt ([[feedback_commits_and_version]]). The todo list is updated here if needed ([[feedback_todo_list]]).

## Open decisions (resolve one at a time, newest answer logged below)
1. RESOLVED (dev, 2026-12-25): central applock gate. The dev chose it because they have added many control variables, so the per-flag lock wiring is a growing burden. Section 3 uses the single-gate approach.
2. RESOLVED (dev, 2026-12-25): defer the vestigial gate-flag removal to its own later section (now Section 5), placed before the docks section, which is always last ([[feedback_docks_section_last]]).
3. RESOLVED (dev, 2026-12-26): Section 1's three fixes as one go-ahead; Sections 2, 3, 4 and 5 each on their own go-ahead; build in numeric order (safest first, the lock gate after the small fixes are verified); docks (Section 6) last.

## Q&A log
- 2026-12-25. Q: Section 3 approach, central applock gate or keep-and-centralize the per-flag save/restore? A (dev): central gate, "because I added like a million variables to control." So Section 3 reads Y each frame, skips all other handlers while applock is set, and deletes the zero/restore blocks.
- 2026-12-25. Q: remove the vestigial gate flags now or later? A (dev): "Save that for a later section." Added as Section 5, before the docks section. The dev also stated the general rule that the docks section is always the last section ([[feedback_docks_section_last]]).
- 2026-12-26. Q: build order and batching? A (dev): agreed with the recommendation. Section 1 batched into one go-ahead, Sections 2 to 5 each on their own, numeric order, docks last. Plan is settled; the dev will commit it before any section is built.
- 2026-12-26. Q: Section 2 scope, only the plain L and R handlers, or also the plain Left and Right arrow handlers found by the re-scan to share their key with Alt seek? A (dev): "do all 4." All four handlers (L, R, Left, Right) now carry the !alt_is_down() guard.
