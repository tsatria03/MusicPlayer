---
name: project_playlists_plan
description: PLANNED (not built) 3.1 feature — user playlists that reference library tracks (no copies); storage data/app/playlists/<name>/tracks.mpf (pointer lines artist|album|file); a Playlist tab to browse and play, a playlist category on the Actions tab to manage, a playback-source concept, in-playlist key rules, and a context-swapping track-end setting (dev design settled 2026-12-31)
metadata:
  type: project
---

The one remaining unfinished todo ([[feedback_todo_list]], [[project_roadmap]]). A playlist is a curated, ordered list of tracks that already live in the library; entries are pointers, not copies, so nothing is duplicated and a song can sit in many playlists. Design settled with the dev across a long discussion; this plan is the record. Build section by section, docks and memory last ([[feedback_docks_section_last]]), the dev commits each section before the next ([[feedback_plan_commit_cadence]]).

## Decisions (all dev-settled)

- Storage: mpl/data/app/playlists/<name>/tracks.mpf, one pointer per line. A pointer is three parts separated by vertical bars, track, album, artist, e.g. `nila|kids tamil rhymes|indian` (dev, 2026-12-31: the reverse of the Library tree's artist|album|file node id, so the track name, the most identifying part, reads first in the file). The track part is stored WITHOUT its file extension (dev, 2026-12-31), so a pointer survives a track being re-encoded to another allowed extension; resolve_track_file in playlistfuncts.nvgt matches it back to the real ogg/mp3/wav file by base name (case-insensitively, first match wins if two share a base). The bar is safe (illegal in Windows names). Line order is play order; adding appends, removing deletes a line. Playlists are data, not sounds, hence under data/app beside the effect presets, sharing the .mpf extension ([[project_sound_layout]], [[project_build_pipeline]]).
- Seeded and shipped: default and favorite are seeded starter playlists that ship with the app (committed, bundled by the data copy, like the default.mpf effect presets), each an empty tracks.mpf. So there is NO gitignore entry for playlists, and playlists leave the sounds containers.
- A playlist entry resolves to the real file sounds/app/music/artists/<artist>/albums/<album>/tracks/<file>. A stale pointer (track moved or deleted) is skipped, not fatal, consistent with the tolerate-missing-folders rule.
- UI split: a new Playlist tab (singular), right after Library, is browse-and-play only (no actions); all management lives in a playlist category on the Actions tab, just before shuffle.
- Tree names: the Library tab's tree is renamed from "Music" to "Artists" (artists stay at the top level, no wrapper node, each collapsed and expandable to albums then tracks). The Playlist tab's tree is called "Playlists".
- Playback source: the app tracks whether playback comes from the library or from a playlist. Starting a playlist (from the Playlist tab) sets the source to that playlist; playing any library track (from the Library tab) returns the source to the library.
- Keys while playing from a playlist: artist arrows say "You cannot play artists in a playlist", album arrows say "You cannot play albums in a playlist"; the track-level previous/next move through the playlist's order; G shuffles a random track within the playlist; R says "You cannot shuffle by artist in a playlist" and O says "You cannot shuffle by library in a playlist".
- Track-end setting swaps by context: during library playback the Playback "when a track ends" list shows its eleven library modes; while a playlist plays it shows three, Repeat the playlist, Shuffle the playlist, Stop after the playlist. Two separate stored values, each persisted, each restored when its context returns ([[project_track_end_plan]]).

## Section 1 — Foundation and the Playlist tab (play a playlist)

Split into 1a (the tab and foundation) and 1b (moving and leaving), each independently testable. The split exists mainly because inserting the Playlist tab after Library renumbers every later tab: in menu.nvgt the keyboard area is tab 1, Actions 2, Controls 3, Effects 4 (also effects_tab_pos), Preferences 5, plus the tabnames name list and the start-control mapping. Keeping that renumber in its own small step (1a) separates it from the navigation behaviour (1b).

### Section 1a — the Playlist tab (PASSED, dev 2026-12-31)

- New file functions/playlistfuncts.nvgt (the includes glob picks up files directly in main/functions, [[project_code_map]]). Helpers: list_playlists() (find_directories under data/app/playlists, names only), playlist_entries(name) (read data/app/playlists/<name>/tracks.mpf with the file class into a string[] of pointer lines, tolerating a missing or empty file, like the effect-preset readers in savefuncts.nvgt), a pointer split via string_split(line, "|") into track/album/artist (track first, extension-less), resolve_track_file matching the base name back to the real ogg/mp3/wav file, and pointer_to_path building sounds/app/music/artists/<artist>/albums/<album>/tracks/<file>.
- Globals in dec.nvgt ([[project_globals_flags]]): the playback source, int playlistmode (0 library, 1 playlist), string playlistname, int playlistindex (position in the playlist). Plus int playlisttrackend (0 repeat, 1 shuffle, 2 stop), declared now, used in Section 3.
- play_from_playlist(name, index): set the source globals (playlistmode=1, playlistname, playlistindex), resolve the entry to a path, and play it through the existing play path (destroy current, play_stationary with loop_current_track(), update start values). Skip a stale pointer.
- Insert a "Playlist" tab (singular) right after Library, which renumbers the keyboard area to 2, Actions 3, Controls 4, Effects 5 (and effects_tab_pos), Preferences 6; add "Playlist" to the tabnames list after "Library" and fix the start-control mapping and the default-Player index (now 2). Build a tree called "Playlists" on it: playlist then track (two levels), each track shown by name (strip_extension of the file), its node id the playlist name and index joined by a bar (name|index; a playlist name cannot contain a bar). Playlist parent nodes are non-activatable.
- Activation: in the loop, get_tree_activated_item(playlisttree); on a track leaf, split the id on the bar and call play_from_playlist(name, index). Mirrors the Library tree's musictree activation that calls play_track.
- Test: the Playlist tab appears right after Library; it lists your playlists (seed default or favorite with a few artist|album|file lines by hand for testing) and their tracks; pressing enter on a track there plays it; every other tab (Player, Actions, Controls, Effects, Preferences) still works, confirming the renumber is correct.

### Section 1b — moving within a playlist and leaving it (PASSED, dev 2026-12-31)

- playlist_advance() and playlist_prev() in playlistfuncts.nvgt: step playlistindex through the entries (wrapping at the ends like the library track nav), resolve and play, skipping stale pointers.
- While the source is a playlist (playlistmode==1), the track-level previous and next (act_prev_track/act_next_track, the Control+arrow keys and the Actions previous/next track leaves) call playlist_prev/playlist_advance instead of the library shuffle_current. The artist and album arrows and the G/R/O shuffle keys are Section 2.
- Returning to the library: play_track (and the other library play points) set playlistmode back to 0, so playing any track from the Library tab leaves the playlist automatically.
- Test: while playing from a playlist, previous and next step through the playlist's order, not the album the song lives in; playing a track from the Library tab's Artists tree returns to library playback and the arrows navigate the library again.

## Section 2 — In-playlist key behaviour (PASSED, dev 2026-12-31)

- While playlistmode==1: the artist arrows speak "You cannot play artists in a playlist" and do nothing; the album arrows speak "You cannot play albums in a playlist"; the track-level previous/next call playlist_prev/playlist_advance; G calls a shuffle-within-playlist (a random entry); R speaks "You cannot shuffle by artist in a playlist"; O speaks "You cannot shuffle by library in a playlist". All still sit under the applock gate, so no Y-lock wiring is needed ([[project_controls]]).
- Test: while a playlist plays, each arrow level and each shuffle key behaves as above; the track keys and G work, the others speak their lines; none of it fires during ordinary library playback.

## Section 3 — Track-end modes: context-swap the Playback setting

- The "when a track ends" list in the Preferences Playback category shows the eleven library modes when playlistmode==0 and the three playlist modes (Repeat the playlist, Shuffle the playlist, Stop after the playlist) when playlistmode==1; it repopulates when the source changes while the tab is open. trackend (0-10) and playlisttrackend (0-2) are stored and edited separately.
- handle_track_end branches on the source: library playback keeps its existing dispatch; a finished playlist track dispatches on playlisttrackend, repeat (advance, wrap at the end), shuffle (random entry), or stop (play through, then stop and say "playlist finished").
- Persist playlisttrackend in savefuncts.nvgt beside trackend ([[project_remember_state_plan]], [[project_settings_save_reload_plan]]).
- Test: a library mode still behaves as before; while a playlist plays the list shows the three modes and each works (repeat loops the playlist, shuffle keeps picking random entries, stop ends with "playlist finished"); switching back to the library restores the previous eleven-mode choice; both survive a save and reload.

## Section 4 — Playlist management on the Actions tab

A playlist category node on the Actions shortcuts tree, just before shuffle, expanding to the management actions. Every action that targets a playlist first asks which one, via a single-choice picker of the existing playlists (the app's menu style). Split into two sub-sections for building and testing.

- 4a, the simple actions: New playlist (prompt for a name, create data/app/playlists/<name>/tracks.mpf), Add current track (choose a playlist, append the currently playing track's pointer), Remove current track (choose a playlist, delete that track's line if present), Rename playlist (choose one, prompt for a new name, rename the folder), Delete playlist (choose one, confirm yes/no, remove it). Writers live in playlistfuncts.nvgt.
- 4b, the checkable-tree actions: Add tracks (choose the target playlist first, then open a tri-state checkable copy of the Artists tree; Space ticks leaves, ticking an album or artist cascades; confirm, and get_tree_checked_items' leaves are appended as pointers, skipping duplicates already in the playlist; each checked leaf id is artist|album|file, so when written it is reversed to pointer order and the file's extension is stripped, giving trackbase|album|artist). Remove tracks (choose the playlist, open a tri-state checkable tree built from only that playlist's own entries, grouped artist then album; confirm, and the checked leaves' lines are deleted). form.nvgt supports this: create_tree_view(caption, checkboxes, tristate), is_tree_item_checked/set_tree_item_checked, get_tree_checked_items, check_tree_branch; Space toggles, arrows expand ([[project_code_map]]).
- Test 4a: create a playlist and see it in the Playlist tab; add and remove the current track; rename; delete with confirmation. Test 4b: add several tracks and a whole album through the checkable tree and see them appended in order; remove some through the playlist's own checkable tree.

## Section 5 — Library tree rename and plumbing

- Rename the Library tree caption from "Music" to "Artists" in menus/menu.nvgt (one create_tree_view caption; top-level artists unchanged).
- Build pipeline ([[project_build_pipeline]]): drop "playlists" from MUSIC_CONTAINERS in build/tools.py (only "artists" remains under sounds/app/music). data/app/playlists ships automatically with the data asset copy (skip_user_state only drops settings.plr and session.plr), so the seeded default and favorite reach the release; confirm nothing skips them.
- .gitignore: remove the old mpl/sounds/app/music/playlists/ line and reword the music-library comment to cover only the artists library; add NO ignore for data/app/playlists (it ships). The dev's own extra test playlists under data/app/playlists would show as untracked; that is fine and the dev manages them.
- Confirm no new global keys need the Y-lock block (the in-playlist rules reuse existing gated keys; management is tree/Actions driven).
- Test: the Library tab's tree announces as "Artists"; a build includes data/app/playlists/default and favorite; the app still runs with the renamed tree.

## Section 6 — Docks and memory (last)

- changelog.txt: four 3.1 entries (dev-agreed count 2026-12-31; exact wording settled here in the docks section): (1) playlists and the Playlist tab, with the in-playlist key behaviour folded in; (2) building and managing playlists from the Actions tab; (3) the when-a-track-ends setting's playlist modes; (4) the Library tree renamed to Artists. 3.1 already held four entries before this feature and the minor cap is ten, so eight total, within the cap.
- readme.txt: a Playlists section (what a playlist is, the Playlist tab, playing from one, the in-playlist key messages), the Actions-tab playlist management, the three playlist track-end modes, and update the line that calls the Library tree "Music" to "Artists".
- todo list.txt: move the playlists item from unfinished to the finished section ([[feedback_todo_list]]); the unfinished section returns to its placeholder.
- memory: project_sound_layout (playlists now data/app/playlists, pointer format, resolution), project_controls (the in-playlist key rules, G/R/O in a playlist), project_globals_flags (the new source and mode globals), project_code_map (new playlistfuncts.nvgt, the Playlist tab), project_feature_map (playlists), project_build_pipeline (MUSIC_CONTAINERS, shipped seeds), project_roadmap (todo done, no unfinished left), and refresh project_version_history only when the 3.1 block closes, not here.

Notes: no change to the music library layout; references only, so no audio is copied and no data migration is needed. BASS plays by the resolved real path, so the flexible-filenames work and the albums/tracks layout both carry over unchanged.
