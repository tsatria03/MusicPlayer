---
name: project_feedback_sounds_plan
description: COMPLETE (2027-01-02, for 3.2, all four sections passed) revive a Feedback Preferences category after Audio holding two checkable lists (Adjustment sounds and Track sounds) so each feedback sound toggles on its own, split the browse sound into its own flag, remove the X and U bulk keys, and fix the shake and choose filenames the dev renamed
metadata:
  type: project
---

# Individual feedback sound toggles (revive the Feedback category)

COMPLETE (2027-01-02): all four sections built and passed, for 3.2 (the 3.2 changelog block is open, not yet released). Closed-version memory (version history, change log summaries, roadmap) refreshes when the 3.2 block closes.

Goal: let the listener turn each feedback sound on or off on its own, instead of the two all-or-nothing group toggles (the General "Enable adjustment sounds" checkbox with the U key, and the Playback "Enable playback sounds" checkbox with the X key). For 3.2. The dev drove the design; this plan records it.

This grew out of the todo item "Add the ability to toggle individual adjustment and playback sounds in the preferences tab." The 3.0 feedback reorg ([[project_feedback_reorg_plan]]) dissolved the old Feedback category because two lone checkboxes did not justify it; with per-sound control there are enough toggles to justify reviving it.

## Settled design

- A revived Feedback category in the Preferences treebook, placed after Audio. It holds two checkable multiselect lists (create_list with multiselect=true, items carry their own checked state, Space toggles, read back with is_list_item_checked). No sub-nodes; two lists directly in the category.
- Adjustment sounds list, items alphabetical: pan, pitch, volume. One to one with the existing flags pansound, pitchsound, volsound.
- Track sounds list, items alphabetical: browse, play/pause, previous/next, rewind/skip, shuffle. Mapping to flags:
  - browse: browse.ogg (moving between artists or albums, the four artist/album navigation actions). A NEW flag, browsefeedback, split off from skipfeedback. Default 1 like the others.
  - play/pause: play.ogg and pause.ogg. One item driving both resumefeedback and pausefeedback together; pausefeedback is the representative for the item's displayed state (the two have always moved together, so they never diverge).
  - previous/next: previous.ogg and next.ogg, gated by skipfeedback (now that browse is split out, skipfeedback covers only these two).
  - rewind/skip: rewind.ogg and skip.ogg, gated by seekfeedback. Unchanged.
  - shuffle: shuffle1/2.ogg, gated by shufflefeedback. Unchanged.
- The X and U bulk keys are removed. They cannot represent a mixed state (their rule is "if all on turn all off, else all on"), so they fight per-sound checkboxes once states diverge. The checkable lists become the single source of truth. Shift+X, the playlist remove-current key, is a separate block and is untouched; plain X and U become free keys.
- Two filename fixes the dev's renames require, since the code still asks for the old names (both sounds are broken in the working tree right now): shake1/shake2.ogg to shuffle1/shuffle2.ogg (three shuffle actions), and choose.ogg to browse.ogg (four artist/album navigation actions). Folded into the first code section so the sounds play again.
- All existing saved keys stay (no persistence migration); browsefeedback is added. readpreffs/writepreffs already handle each flag by name.
- Version stays 3.2 (the 3.2 changelog block is already open from the save-location move); these entries add to it, no version bump.

## Sections (code first, docks last; one commit each)

### Section 1: sounds and flags (musicfuncts.nvgt, dec.nvgt, savefuncts.nvgt) - DONE (passed 2027-01-01)
- musicfuncts.nvgt: change the three shuffle actions from shake to shuffle, and the four artist/album navigation actions from choose.ogg to browse.ogg.
- dec.nvgt: declare browsefeedback=1 beside the other feedback flags.
- musicfuncts.nvgt: gate the four browse.ogg plays on browsefeedback instead of skipfeedback, leaving the two track prev/next actions on skipfeedback.
- savefuncts.nvgt: read and write browsefeedback in readpreffs/writepreffs.
- Test: the shuffle and browse sounds play again; browse still fires on artist/album moves, previous/next on track moves.

### Section 2: remove the bulk keys (music.nvgt) - DONE (passed 2027-01-01)
- Delete the plain-X playback-sounds block and the U adjustment-sounds block. Leave Shift+X (playlist remove-current) alone.
- Test: X and U no longer toggle the sounds; Shift+X still removes the current track from a playlist.

### Section 3: the Feedback category (menu.nvgt) - DONE (passed 2027-01-02)
- Remove the General "Enable adjustment sounds" checkbox and the Playback "Enable playback sounds" checkbox, their shadow ints and their two-way sync blocks.
- Add a Feedback category node after Audio, with two checkable multiselect lists:
  - Adjustment sounds: pan, pitch, volume.
  - Track sounds: browse, play/pause, previous/next, rewind/skip, shuffle.
- Set each item's initial checked state from its flag (play/pause from pausefeedback). Apply changes live (read the lists' checked states into the flags by change-detection each frame) and persist on Save, the same lifecycle the checkboxes had, minus the key sync.
- Test: toggling each item silences or restores exactly that sound; settings persist on Save and revert on Reload.

### Section 4: docks (changelog, readme, todo) - last - DONE (2027-01-02)
- Changelog, two entries in the open 3.2 block (newest build on top, so the feature entry, built last in section 3, sits above the key-removal entry from section 2):
  - Feature entry: the individual sound toggles and the revived Feedback category after Audio with its two lists. Does not mention the keys.
  - Removed entry: the X and U bulk sound-toggle keys, opening with Removed.
  - No entry for the shake-to-shuffle and choose-to-browse file renames: the dev confirmed the audio is unchanged, so there is no player-facing difference (2027-01-01).
- Readme: a Feedback category section describing the two lists and what each item silences; remove X and U from the key list and the sound-toggle description.
- Todo: mark "Add the ability to toggle individual adjustment and playback sounds in the preferences tab" finished.

## Open items
- The browse list label is "browse" and the file is browse.ogg (the dev renamed it from brows.ogg so a screen reader does not read it like eyebrows).
