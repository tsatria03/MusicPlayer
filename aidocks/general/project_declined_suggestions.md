---
name: project_declined_suggestions
description: feature suggestions Claude offered that the dev chose not to take; do not re-suggest these unless the dev raises them first
metadata:
  type: project
---

Feature ideas Claude proposed and the dev declined (did not add to the todo list). Do not suggest these again; the dev will bring one up if they change their mind. Check this list before offering new suggestions ([[project_feature_map]], [[feedback_todo_list]]).

Declined on 2026-12-26 (offered while brainstorming, not chosen):
(Sleep timer was here but the dev revisited it on 2026-12-31 and queued it in the todo list, so it is no longer declined.)
- Independent speed control: change playback tempo without changing pitch (BASS_FX time-stretch), as a companion to the pitch control. Revisited 2026-12-31 and kept closed: the app's pitch control is really varispeed (it scales BASS_ATTRIB_FREQ, so it changes speed and pitch together), and a true tempo-without-pitch control needs a BASS_FX tempo stream (BASS_FX_TempoCreate, BASS_ATTRIB_TEMPO) which the ported engine does not create or expose, so it would require editing sound.cpp. (A pitch-shift-without-speed effect, BASS_FX_BFX_PITCHSHIFT, IS exposed via set_fx, but that is the opposite axis from tempo.)
(Type-to-find search was here but the dev revisited it on 2026-12-31 and queued it in the todo list, so it is no longer declined.)

Declined on 2026-12-31 (offered as 3.2 suggestions, not chosen):
- Bookmarks within a track: set and jump back to named positions inside a single track, beyond the one A-to-B loop. The dev said they do not need it.
- Read embedded track information: show a song's title and artist from the tags inside the file, instead of only the file and folder names, in the trees and the spoken readouts. Checked 2026-12-31: this needs an engine change, NOT script-only. BASS can read tags via BASS_ChannelGetTags (ID3v2/ID3v1/OGG comments), but the ported engine exposes no tag reading at all (the sound class has no get-tags method and nothing wraps BASS_ChannelGetTags), so it would require a C++ change to sound.cpp, like the EQ and tempo.
- Equalizer on the Effects tab: a multi-band EQ to shape the tone. Declined because it would require editing the internal engine: the ported sound.cpp set_fx wrapper exposes no equalizer (only highpass/lowpass/bandpass from the biquad filter, plus the other named effects), so a real EQ needs a C++ change to surface BASS_FX_BFX_PEAKEQ or the peaking/shelf BQF modes, and the engine code is treated as read-only.
- Favorites key: one player key to add or remove the currently playing track from the Favorites playlist. Script-only (the favorite seed and the add/remove-current-track actions already exist), just not chosen.
- Layer more than one effect at once: let the Effects tab stack several effects via set_fx's effect index, rather than one at a time. Script-only (the engine already supports multiple effects by index), just not chosen.

The suggestions the dev DID take are in the todo list (mpl/docks/todo list.txt), not here: remember settings between sessions, resume the last album and track, a configurable seek amount, and a choice of what happens when a track ends (repeat, next, or random) instead of always looping.
