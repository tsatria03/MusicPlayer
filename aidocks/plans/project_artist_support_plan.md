---
name: project_artist_support_plan
description: DRAFT plan for the "add artist support" todo item (now a forms prerequisite): group the music library under artists and let the listener browse and play albums and tracks by artist; the navigation keys are the first thing to settle
metadata:
  type: project
---

Status: SETTLED (2026-12-26), awaiting the dev's commit of this plan before any section is built. No code yet. Build order: Section 1 (three-level foundation, navigation, startup) first, since it also restores playback, then Section 2 (shuffle), Section 3 (readouts), then Section 4 (docks) last; one go-ahead each. Scope: the todo item "Add artist support to the app so you can play albums and tracks from them", now a prerequisite for the forms rebuild ([[project_forms_exploration_plan]]) so the later Library tab can be built with artists in place. The dev runs and builds ([[feedback_dev_runs_and_builds]]).

## Where we are today
The files are now artist/album/track (the dev reorganized them: default and favorite on top), but the CODE still reads a flat library, globbing albums directly under sounds/app/music/<album>/ and tracks as music1, music2 inside ([[project_sound_layout]]). So the old flat code no longer finds the music (its default album 3dyw is now under default/3dyw); Section 1 fixes that. For reference, the old navigation and keys are: Navigation ([[project_controls]]): Left/Right move between albums, Control or Shift plus Left/Right between tracks in the album, G shuffles a track in the album, R shuffles a random album and track, Semicolon announces the album folder, Apostrophe announces the playing track and its folder. There is no artist level.

Keys currently free, after the prerequisite removals: Tab, Enter and Backspace are now unused, BUT they are reserved for the coming forms (focus move, activate, edit), so the artist keys should NOT reuse them. Up and Down are used by the wait timer; Alt plus arrows are seek.

## Design areas (to decide one at a time)
1. Data model: how an artist is represented (for example a new folder level, sounds/app/music/<artist>/<album>/track, so artist contains albums which contain tracks). The key scheme depends on this.
2. Navigation keys: which keys move between artists, and how they sit alongside the existing album (Left/Right) and track (Control/Shift plus Left/Right) keys, without using the forms-reserved Tab/Enter/Backspace.
3. Announcement keys (dev, 2026-12-26): each key speaks ONE name, plainly, with no lead-in. Slash = artist, Semicolon = track, Apostrophe = album. This swaps Semicolon and Apostrophe from their old roles (Semicolon was the album, Apostrophe the track). They report the current selection; since changing artist, album or track plays it immediately, focused and playing are the same thing.
4. Shuffle and play: whether G and R take artists into account (for example a random artist), and what Left/Right do once there are three levels.
5. Name source RESOLVED (dev, 2026-12-26): the names come from the folder and file structure (option A), established by the reorg into artist/album/track. Artist = the top folder (default/favorite today), album = the second folder (gc etc.), track = the file name with its extension stripped. No "you're focused/playing" lead-in; each key just speaks its one name. For the audio-game content the names are ids (default, gc, music5); for mainstream music the dev names the folders and files with real names (the iTunes Track - Artist - Album pieces become the artist folder, album folder and track file). So the app does NOT parse a combined filename; it reads each level from its folder or file.

6. Docks (last): changelog, readme key list, and moving the todo item to finished. Changelog entries to decide together, and the dev specifically wants one for the R shuffle change (R now shuffles albums only within the current artist, not the track within the album), alongside entries for artist support itself and the new navigation and shuffle keys. The readme key list is rewritten for the new arrow ladder (Left/Right artist, Shift album, Control track) and the O artist shuffle.

## Open decisions (one at a time)
1. RESOLVED (dev, 2026-12-26): data model is artist/album/track, i.e. sounds/app/music/<artist>/<album>/track. An artist is a folder of album folders. The dev reorganized the gitignored library on 2026-12-26: the top folders (the "artists") are default (holding 3dyw, gc, stw) and favorite (holding aac, awd, bk, dl, echos, manamon, rc, rsg, sbyw); tracks are still music1..N. NOTE: these top folders are organizational buckets (default, favorite), not real artist names, which makes a readout like "by default" read awkwardly; the readout wording (decision 4) has to account for that.
2. RESOLVED (dev, 2026-12-26): a three-level ladder on the arrows. Left/Right = previous/next artist; Shift+Left/Right = previous/next album; Control+Left/Right = previous/next track. This reassigns the plain arrows from album to artist, and splits today's combined Control-or-Shift (both moved tracks) into Shift for album and Control for track. Plain is the top level, Shift the middle, Control the bottom.

3. Shuffle keys (partly settled, dev 2026-12-26): G shuffles a random track in the current album (unchanged). R shuffles a random album and plays its first track (no longer randomizing the track within the album). O (the one free letter) shuffles to a random artist. This mirrors the arrow ladder: O artist, R album, G track. RESOLVED (dev, 2026-12-26): R draws albums from within the current artist and plays the new album's first track; O draws from all artists and lands on the new artist's first album, first track; G unchanged. So O is the only shuffle that crosses artists.

## Build sections (proposed: 3 code sections, then docks last)
- Section 1: three-level foundation and navigation. dec.nvgt adds the current-artist global and defaults; musicfuncts.nvgt makes the album and track helpers and the play path artist-aware (sounds/app/music/<artist>/<album>/<track>) and adds a get_new_artist; music.nvgt does the startup pick (an initial artist, album and track) and the arrow ladder (Left/Right artist, Shift+Left/Right album, Control+Left/Right track) with auto-play landing on the first track for an artist or album move. After this you can browse and play across all three levels. This is one section because the paths, helpers, navigation and startup are all coupled and must change together for the app to compile and play.
- Section 2: shuffle on the new structure. G shuffles a random track in the current album; R a random album within the current artist, first track; O a random artist, first album and first track.
- Section 3: readouts. Slash speaks the artist, Semicolon the track, Apostrophe the album, each the one name only with no lead-in (reassigning Semicolon and Apostrophe, adding Slash).
- Section 4 (docks, last): the 2.7 changelog entries (artist support, the new navigation and shuffle keys, and the R shuffle change), the readme key-list rewrite for the new ladder and keys, and moving the todo item to the finished section.

Build order: Section 1, then 2, then 3, then the docks section last; one go-ahead each.

## Q&A log
- 2026-12-26. Q: data model? A (dev): "artist/album/track". So a new top folder level; code reads three levels.
- 2026-12-26. Q: navigation keys? A (dev): Left/Right = artist, Shift+Left/Right = album, Control+Left/Right = track. (Reassigns plain arrows to artist; splits Control and Shift so Shift = album, Control = track.)
- 2026-12-26. Q: shuffle keys? A (dev): R shuffles albums only, not the track within the album (so R picks a random album and plays its first track); and O = artist shuffle. G stays a track shuffle in the current album.
- 2026-12-26. Q: R scope and landing? A (dev): agreed R is within the current artist, O crosses all artists, both land on the first track. The dev also wants a changelog entry for the R shuffle change in the docks section.
- 2026-12-26. Q: artist announce key? A (dev): Slash = artist display. The dev also noted the readouts read awkwardly now the app is library based (artist/album/track) and wants them reworded; wording being drafted.
- 2026-12-26. Dev: readouts must not say "you're focused/playing"; speak names plainly. Gave iTunes-style real examples (Track - Artist - Album). App was audio-game-music first, now plays mainstream too.
- 2026-12-26. Q: name source A (folders/files) or B (parse a Track - Artist - Album filename)? A (dev): implicitly A, by assigning the readout keys and organizing the library by artist. Slash = artist, Semicolon = track, Apostrophe = album; each speaks only that one name; names come from the folder/file structure.
- 2026-12-26. Q: do artist/album moves auto-play? A (dev): agreed, auto-play. Moving between artists or albums plays immediately and lands on the first track (a track move plays that track); moving and playing are one action, so the readouts always match what is heard.
- 2026-12-26. Q: the three-code-section split (foundation+nav, shuffle, readouts), then docks? A (dev): "looks good". Plan settled; the dev commits it before building, Section 1 first.
