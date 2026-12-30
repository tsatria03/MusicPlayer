---
name: project_value_ranges_plan
description: COMPLETE (2026-12-29, built in four sections): widened volume (0 to -100), pan (-100 to 100) and pitch (5 to 1000 percent); drop the semitone model for pitch in favour of raw percent; strip the descriptive word labels from the V/N/H readouts so they speak raw numbers. Master volume is already -100..0. Four sections: volume, pan, pitch, docks.
metadata:
  type: project
---

# Wider value ranges, raw readouts, percent pitch

Goal and decisions, all settled with the dev 2026-12-29:
- Volume range 0 to -100 dB (was 0 to -50). Default stays 0.
- Pan range -100 to 100 (was -50 to 50). Default stays 0.
- Pitch range 5 to 1000 percent (was 25 to 400), and pitch stops being a semitone value: the 12*log2 conversion goes away entirely. Pitch is a raw percent everywhere, reset 100. The Pitch spin box shows whole-number percent (step 1, no decimals, no minus since the min is above 0). The I and K keys adjust by 1 percent, F and J by 5 percent (were 0.1 and 1 semitone), so the value walks 100, 105, 110 and so on.
- Master volume is ALREADY -100 to 0 (dec.nvgt line 15 and its Audio slider in menu.nvgt), so it is NOT touched.
- All three on-demand readouts drop their descriptive word labels and speak the raw value: V = "Music volume, X decibels"; N = "Music pan, X" (no center/left/right words, the minus sign is the only left cue); H = "Music pitch, X" (just the number: no semitones, no high/low words, and no "percent" unit either; the dev decided pitch reads bare like pan).
- The +/-5 keyboard step keys get a proper clamp so they can no longer overshoot the limits (today's "not equal to the limit" guards can overshoot when starting from a non-multiple; the wider ranges make that overshoot land further out).

Files in play: globals/controls.nvgt (the scroll/step/reset and the spoken adjustment values), globals/music.nvgt (the V/N/H on-demand readouts), menus/menu.nvgt (the three Controls sliders and the pitch two-way binding). dec.nvgt needs no change: the defaults and the master-volume range are already right. Docks: changelog.txt, readme.txt. Memory: [[project_audio_model]], [[project_controls]], [[project_feature_map]].

## Section 1 - Volume (DONE and passed, dev confirmed 2026-12-29)
- controls.nvgt: change the -50 limits (the scroll-down guard and the step-down) to -100; rework volume_step_down and volume_step_up to clamp(musicvolume +/- 5, -100, 0) and act/announce only when the value actually changes, so a 5 dB step can no longer overshoot.
- menu.nvgt: the Volume slider minimum -50 to -100.
- music.nvgt: the V readout drops the loud/quiet label ladder and speaks "Music volume, " + musicvolume + " decibels".

## Section 2 - Pan (DONE and passed, dev confirmed 2026-12-29)
- controls.nvgt: change the four -50 and 50 limits (pan scroll and step, both directions) to -100 and 100; clamp the +/-5 pan steps the same way as volume.
- menu.nvgt: the Pan slider min and max -50/50 to -100/100.
- music.nvgt: the N readout drops the center/left/right words and speaks "Music pan, " + musicpan.

## Section 3 - Pitch (DONE and passed, dev confirmed 2026-12-29)
- controls.nvgt: replace the geometric semitone math in pitch_scroll_down/up and pitch_step_down/up with linear percent moves, scroll +/-1 and step +/-5, each clamped to 5..1000; when spokenpitch is on the spoken value becomes just the number (no "percent" unit) instead of semitones; reset_pitch stays at 100.
- menu.nvgt: the Pitch slider becomes a raw percent spin box, create_slider("Pitch", musicpitch, 5, 1000, "", 1, true) (unit dropped so the spin box reads just the number) instead of the semitone -24..24 step 0.1; the two-way binding becomes musicpitch = clamp(get_slider(pitchslider), 5, 1000) and else set_slider(pitchslider, musicpitch), dropping the 12*log2 conversion on both sides.
- music.nvgt: the H readout drops the high/low label ladder and the semitone conversion, speaking "Music pitch, " + musicpitch (the bare number).

## Section 4 - Docks and memory (DONE 2026-12-29)
- changelog.txt: 3.0 entries for the wider ranges and for the raw readouts plus the percent pitch (likely two entries; confirm the count at build; the block is at 15 of 20).
- readme.txt: update the Controls tab section (new ranges; pitch now percent, whole numbers, not decimal semitones), the V/N/H lines in the keyboard-commands list, and any other place pitch is described in semitones or the ranges are quoted. Re-read it first; the dev edits it directly ([[feedback_keep_readme_in_sync]]).
- memory: project_audio_model (the new ranges and the removal of the semitone model), project_controls (I/K and F/J now percent, V/N/H raw), project_feature_map (the volume/pan/pitch section).

## Notes
- musicpitch stays a double, so session.plr and update_sound_start_values are unchanged; values stay whole because the steps are integers and the spin box step is 1.
- Cadence: the dev commits this plan before Section 1, and commits each section before the next ([[feedback_plan_commit_cadence]]); docks are the last section ([[feedback_docks_section_last]]). version_history and the roadmap refresh only when the 3.0 block closes ([[project_version_history]]).
