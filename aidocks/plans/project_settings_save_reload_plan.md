---
name: project_settings_save_reload_plan
description: Plan to give the Preferences settings a manual save and reload like the session has, with Shift+S to save and Shift+L to reload, plus a Reload settings button next to Save settings; four sections (three code, one docks), designed with the dev 2026-12-29
metadata:
  type: project
---

Status: building (2026-12-29). Sections 1 (Save: act_save_settings, Shift+S, the Save settings button pointed at it) and 2 (Reload: Shift+L, reloadsettings_requested, the full Preferences resync) DONE and PASSED. Section 2 also fixed the output-device revert: the device is stored by name, so a saved "default" (empty name) left readpreffs unable to re-point it; the reload now resolves the name to an index itself, falling back to device 1, and assigns sound_output_device to switch back. Section 3 (the Reload settings button in Preferences, placed before Save settings at the dev's request, both shown on every category page, wired to reloadsettings_requested) DONE and PASSED. Section 4 (docks and memory) DONE (2026-12-29). COMPLETE: one changelog entry (Shift+S / Shift+L and the Reload settings button), the readme Preferences intro and a "Saving your settings" key section, and the memory refresh. One commit per section, each committed by the dev before the next ([[feedback_plan_commit_cadence]]).

## Goal
Mirror the session's manual save/reload (Control+S / Control+L on sd/session.plr) for the Preferences settings (st/settings.plr):
- Shift+S saves settings (same as the existing Save settings button), speaks "settings saved".
- Shift+L reloads settings: re-read settings.plr and revert any unsaved changes back to the last saved state, speaks "settings reloaded". This is the "they return to their last saved state next launch" behavior, now on demand.
- A "Reload settings" button in the Preferences tab, next to Save settings, does the same as Shift+L.

The keys live in handle_player_keys (music.nvgt), so they work from the Player tab's keyboard area, exactly like Control+S / Control+L.

## The hard part (reload)
readpreffs() already re-reads every setting into its global and re-applies the live ones (mastervolume -> sound_master_volume, the output device, the voice via tts_load_config). But every Preferences control was built from those globals, and the loop mirrors each control into its global every frame. So after readpreffs the UI still shows the old values and, worse, the per-frame mirrors (especially the one-way ones) would overwrite the reloaded globals right back. So a reload must, in one pass: call readpreffs(), apply_music_fx() (effects on/off may have changed), and then set EVERY Preferences control to match its reloaded global and reset its change-detection shadow, so nothing gets clobbered. This full-tab resync is the bulk of the work, the Preferences-wide version of what restore_effect_ui does for the Effects tab.

Controls to resync (all in the prefs subform, show_player locals): askcheck/pauseesccheck/fadecheck; effectcheck (+ last_effectchk, then apply_music_fx); adjgencheck (+ last_adjgen); playbackcheck (+ last_playback); speedlist (+ last_speed/last_speedpos); seeklist (+ last_seek/last_seekpos); startuptablist; spokenvolcheck/spokenpancheck/spokenpitchcheck; spokenartistcheck/spokenalbumcheck/spokentrackcheck; muteaudiocheck/mutespeechcheck/pausecheck; devlist; mastervolslider. (The Controls-tab volume/pan/pitch sliders are session state, not settings, so reload does not touch them.)

## Sections (dev wants the save side first)
- Section 1 (code): Save. Add act_save_settings() (writepreffs + speak "settings saved"). Bind Shift+S to it in handle_player_keys (read KEY_S once, branch: Control -> save session, Shift -> save settings, else -> volume down). Point the existing Save settings button at the helper too (so both say the same thing; note its speech becomes the lowercase "settings saved").
- Section 2 (code): Reload. A global flag reloadsettings_requested set by Shift+L (read KEY_L once, gated so plain L still resets volume, Alt+L still reads position, Control+L still reloads the session). show_player's loop handles the flag: readpreffs(), apply_music_fx(), the full control resync above (set each control from its global and reset its shadow), then speak "settings reloaded".
- Section 3 (code): the "Reload settings" button in the Preferences tab, created next to Save settings (buttons last on the tab), wired to set reloadsettings_requested, so it does the same as Shift+L.
- Section 4 (docks + memory): changelog (likely one or two entries: the save key, and the reload key plus button), readme (the Preferences intro / Save settings area gains the reload option and the two keys; the key list gains Shift+S and Shift+L), and the memory refresh ([[project_controls]], [[project_feature_map]], [[project_globals_flags]] for reloadsettings_requested, [[project_version_history]]).

## Key guards (read-a-key-once rule, [[project_nvgt_gotchas]])
- S: one read of key_pressed(KEY_S), branched Control (save session) / Shift (save settings) / plain (volume down by 5).
- L: the branches lead with their modifier test so only one KEY_L read happens per frame: Control+L key_pressed -> reload session; Shift+L key_pressed -> reload settings; plain (no Alt/Control/Shift) key_repeating -> reset volume; Alt+L key_repeating (in the Alt block) -> position.

## Notes
- reloadsettings_requested parallels reload_requested (the session reload flag, dec.nvgt): a transient one-shot handled in the loop, not a toggle or a saved value.
- Speeches lowercase to match the session ("session saved"/"session reloaded"): "settings saved"/"settings reloaded".
- No tree leaves for settings (the session uses Actions-tree leaves; settings uses the Preferences buttons instead), unless the dev wants them.
