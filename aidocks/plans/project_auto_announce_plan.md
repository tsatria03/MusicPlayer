---
name: project_auto_announce_plan
description: COMPLETE (shipped in 3.1, all three sections passed 2026-12-31) — turn the three Speech Announcements checkboxes (announce artist/album/track changes) into three four-option lists (Never / While browsing with the keys / When a track changes on its own / Both), so changes that happen automatically (a track-end transition or a playlist advancing) can be spoken, not only the ones you make with the arrow keys (dev settled 2026-12-31)
metadata:
  type: project
---

A small 3.1 follow-up to the playlists work. Today the Speech category's Announcements node has three checkboxes, "Announce artist changes", "Announce album changes" and "Announce track changes", that speak the new name only when YOU move with the arrow ladder (plain arrows artist, Shift album, Control track). The dev wants an automatic counterpart, so a change the app makes on its own (a track-end transition under Playback > Transitions, or a playlist advancing/shuffling) can also be spoken. Rather than add three more checkboxes, each checkbox becomes a four-option list that folds the manual trigger and the new automatic trigger into one control per level. Build section by section, docks and memory last ([[feedback_docks_section_last]]), the dev commits each section before the next ([[feedback_plan_commit_cadence]]).

## Decisions (dev-settled 2026-12-31)

- Three lists, not three more checkboxes, reusing the existing names so no new controls appear: "Announce artist changes", "Announce album changes", "Announce track changes". Each a list with four options in this order: Never; While browsing with the keys; When a track changes on its own; Both. (The first option was "Off" in the initial build, renamed to "Never" as the final wording.)
- The four options are the full cross of two independent yes/no triggers (speak on key-nav, speak on auto-advance): Never = neither, keys = manual only (today's behavior), automatic = auto only, Both = both.
- Backward compatible by design: the three globals spokenartist/spokenalbum/spokentrack change from 0/1 to a mode index 0-3, and the old values line up, 0 = Never and 1 = While browsing with the keys, so a saved settings.plr from 3.0 keeps its exact behavior with no migration.
- Automatic side keys off what actually changed on the advance (there is no key level for an automatic move): the track level speaks on every auto-advance; the album level speaks only when the new track is in a different album; the artist level only when it is a different artist. This mirrors how the manual three compose.
- Home: Speech > Announcements, where the three live now (they just change control type). The three value-while-adjusting checkboxes (spokenvolume/spokenpitch/spokenpan) stay checkboxes and stay in this node.

## Settled (dev, 2026-12-31)

- Automatic spoken format: when an auto-advance changes more than one enabled level at once, speak ONE utterance (so speech does not interrupt itself), built from only the levels that both changed and are enabled, each as a short label plus the name, in track, album, artist order: "track Nila", or "track Nila, album kids tamil rhymes", or "track Nila, album kids tamil rhymes, artist indian". The automatic side is labeled (the manual side keeps its bare name per level), since an automatic change could be any level and needs disambiguating. Track leads because the new track is what is now playing.
- Control order: follow [[feedback_form_control_order]] (lists before checkboxes), so the three lists move ABOVE the three value-adjust checkboxes in the Announcements node. New node order: Announce artist / album / track changes (the three lists), then Announce volume / pitch / pan changes (the three checkboxes).

## Section 1 — the three lists, storage and persistence (PASSED, dev 2026-12-31)

- dec.nvgt: redocument spokenartist/spokenalbum/spokentrack as mode indices 0-3 (0 Never, 1 keys, 2 automatic, 3 both), default 0. No new globals.
- menu.nvgt, Speech > Announcements: replace the three create_checkbox calls with three create_list calls, each adding the four items in order, and set each list's position from its global. Place the three lists before the three value-adjust checkboxes (control order). Keep the Alt accelerators off these (the node's controls carry none today).
- The loop mirror: one-way mirror each list position into its global (no key sets these), replacing the old is_checked mirror. The settings-reload block (reloadsettings_requested): set each list position from the reloaded global instead of set_checkbox_mark. Persistence via readpreffs/writepreffs is unchanged (same keys, now holding 0-3), see [[project_globals_flags]], [[project_settings_save_reload_plan]].
- Test: the three lists appear with the four options, open on the saved value (Never by default, and a 3.0 settings.plr that had one on opens on "While browsing with the keys"); changing one persists on Save and reverts on Reload; the value-adjust checkboxes still work.

## Section 2 — firing on the manual and automatic triggers (PASSED, dev 2026-12-31)

- Manual: the arrow-ladder helpers in musicfuncts.nvgt (act_prev_artist/act_next_artist speak the artist, act_prev_album/act_next_album the album, act_prev_track/act_next_track the track) announce when the level's mode has the manual bit, i.e. change `== 1` to `(== 1 or == 3)`. Existing behavior (mode 1) is unchanged.
- Automatic: in handle_track_end (musicfuncts.nvgt) and handle_playlist_track_end (playlistfuncts.nvgt), snapshot artisttype/albumtype/tracktype BEFORE the advance, and after it, announce the levels that both changed and have the automatic bit (mode 2 or 3), as one labeled utterance (label plus name, track then album then artist, only the changed-and-enabled levels). The shuffle keys (G/R/O) stay silent on manual press as today; only the auto-advance paths announce, and they do not route through the arrow-ladder helpers, so there is no double-announce.
- Test: with a level set to Automatic or Both, letting a track end under each Transitions mode (library and playlist) speaks the changed levels; with keys-only it stays silent on auto-advance but still speaks on arrow nav; Never stays silent; crossing into a new artist with all three enabled speaks once, not three clobbering announcements.

## Section 3 — docks and memory (last) (DONE, dev 2026-12-31: changelog entry added at the top of 3.1 (the tenth, at the cap), readme Announcements rewritten as the three lists, memory refreshed across globals_flags, feature_map, controls and code_map)

- changelog.txt: one 3.1 entry, a change to existing settings, opening "Made it so" (the announce artist/album/track settings are now lists with four choices, never, while browsing with the keys, when a track changes on its own, or both, so the app can also speak changes it makes on its own). This would be the tenth entry in the 3.1 block, landing exactly on the minor cap of ten, so no room for more without merging ([[feedback_changelog_rules]]).
- readme.txt: rewrite the three announce lines in the Speech Announcements section as the four-option lists, explaining the automatic case.
- todo list.txt: added to the top of the finished section at the dev's request (2026-12-31), even though it was not a standing unfinished item: "Add a way to announce artist, album and track changes when a track changes on its own, alongside announcing them while you browse with the keys."
- memory: project_globals_flags (the spoken* trio now 0-3 modes, not 0/1), project_feature_map (the three lists and the automatic announcements), project_controls (announcements now cover automatic changes too), project_code_map (the handle_*_track_end announce step) ([[project_feature_map]], [[project_controls]]).
