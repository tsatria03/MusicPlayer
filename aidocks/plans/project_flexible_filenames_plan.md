---
name: project_flexible_filenames_plan
description: 3.1 feature, COMPLETE 2026-12-30 (Section 1 code DONE and PASSED, Section 2 docks and memory done) — let music track files be named anything, removing the "music*" glob requirement; match by audio extension, strictly ogg, mp3 and wav (dev, 2026-12-30); one code section plus a docks-and-memory section
metadata:
  type: project
---

Goal: remove the requirement that every track file be named starting with the word "music". Today the track list comes from find_files(".../tracks/music*"), so files must be music1, music2, and so on. This is the top unfinished todo item ([[feedback_todo_list]], [[project_roadmap]], [[project_sound_layout]]).

Decided (dev, 2026-12-30): the audio allowlist is strictly ogg, mp3 and wav. No FLAC or Opus, so no bassflac/bassopus plugin DLLs are needed. (The engine's sound.cpp tries to load bassflac and bassopus, but this app ships only bass.dll, bass_fx.dll and bassmix.dll in lib, so those plugins fail to load anyway; FLAC/Opus are out of scope, [[project_build_pipeline]].)

Mechanism: the "music" prefix is forced only by the track-file glob; nothing downstream assumes it, since each track is stored and matched by its full filename (tracktype). So the whole change lives in the file-listing step. BASS detects format by file content, not extension, so the extension filter only decides which files the app will attempt to list and play.

## Section 1 — core (code only) — DONE and PASSED 2026-12-30

- Add a helper in functions/musicfuncts.nvgt: `string[] list_tracks(string artist, string album)`. It builds the base path "sounds/app/music/artists/" + artist + "/albums/" + album + "/tracks/", globs find_files(base + "*"), keeps only files whose lowercased extension is ogg, mp3 or wav (so cover art and other non-audio files are skipped), sorts the result with natural_number_sort, and returns the full paths (matching current find_files behaviour, so callers still strip_directory for the filename).
- Route every track-listing spot through the helper, dropping the inline find_files(".../tracks/music*") and its separate sort. The spots (about eleven): in musicfuncts.nvgt — get_new_track, change_album, change_artist, advance_in_order (its album and artist branches), wrap_to_scope_start, play_random_in_artist, play_random_in_library; in globals/music.nvgt — the start_playback resume; in menus/menu.nvgt — the Library tree build (uses libartists[la] and libalbums[lb]).
- Leave the artist and album directory globs (artists/* and artists/<artist>/albums/*) unchanged; only the track-file glob changes.
- Result: any filename works; track order is by filename under the natural-number sort (so music1..music10 still order correctly, and arbitrary names sort sensibly).
- Test: the existing library still plays (its names are music*, which still match); drop a differently-named ogg, mp3 or wav into an album's tracks folder and confirm it appears in the Library tree and plays; put a non-audio file (for example a .txt or an image) in a tracks folder and confirm it is ignored.
- DONE and PASSED (2026-12-30): all three checks passed on the dev's machine. The existing music* library was unchanged; a freely-named album (artist habica, album "tamil rhymes", twenty arbitrarily-named .mp3 tracks, with a space in the album name) appeared and played; a New File.txt dropped in a tracks folder was ignored. Two NVGT traps were hit and fixed during the build: the local array could not be named `out` (reserved word), and the append method is insert_last, not insertLast ([[project_nvgt_gotchas]], both recorded there).

## Section 2 — docks and memory (last, [[feedback_docks_section_last]]) — DONE 2026-12-30

- changelog.txt: a 3.1 entry, for example "Made it so your track files can now be named anything, as long as they are ogg, mp3 or wav files; they no longer have to start with the word music."
- readme.txt: rewrite the "Adding your own music" section to drop the "name them starting with the word music" rule, say the track files can be named whatever you like as long as they are ogg, mp3 or wav, and keep the albums and tracks folder structure and the natural-number order note.
- todo list.txt: move the item from the unfinished section ("****Unfinished:") to the top of the finished section as "**Finished:" ([[feedback_todo_list]]).
- memory: refresh project_sound_layout (the music* requirement is gone; list_tracks now filters by the ogg/mp3/wav extension allowlist) and project_roadmap (mark the todo done).

Notes: no data migration, no save-format change, backward compatible.
