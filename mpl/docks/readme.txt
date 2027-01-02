Welcome to music player!

Music player is a simple, fully accessible music player for your own collection, made for screen reader users. Everything is spoken and the whole app runs from the keyboard, so you can use it with your eyes closed. There are no visuals and nothing to point at. When you open it, it picks up where you left off: the track, volume, pan, pitch and effect from your last saved session, playing and looping while you explore. The very first time you run it, before you have saved a session, or if that track is no longer there, it starts on a random one instead.

Adding your own music

The app comes without any music, so you fill it with your own. Put your files under the folder sounds, then app, then music, then artists. Inside artists, make a folder for each artist. Inside an artist, make a folder named albums, and inside that a folder for each album. Inside an album, make a folder named tracks, and put the track files in there. The track files can be named anything you like. They only need to be ogg, mp3 or wav files, and any other kind of file in a tracks folder, such as cover art, is ignored. Your artist and album folders can be named whatever you like, but the albums and tracks folders must have exactly those names. The app plays the tracks in order by name.

Moving around the app

The app is laid out as a row of tabs: Library, Playlist, Player, Actions, Controls, Effects and Preferences. Move between the tabs with the left and right arrow keys. Within a tab, press Tab to step forward through that tab's controls and Shift plus Tab to step back.

Many of those controls also have an alt shortcut, so you can jump straight to one without tabbing to it. On the tab the control is on, hold alt and press the control's letter. Each control also speaks its shortcut when you land on it. The shortcuts, by tab:

Controls tab: Reset volume is alt V, Reset pitch is alt I, Reset pan is alt A.
Effects tab: the effect type list is alt E, the preset list is alt P, Delete preset is alt D, Rename preset is alt N, Save preset is alt T.

Preferences tab: Output device is alt O, Startup tab is alt U, Adjustment timer speed is alt J, Seek amount is alt K, When a track ends is alt H, Adjustment sounds is alt A, Track sounds is alt T, Master volume is alt M, Configure voice is alt C, Preview voice is alt W, Reload settings is alt L, Save settings is alt S.

The Player tab is special. It is a keyboard area that captures all of the live playback keys listed later in this file, so while you are on that tab the arrow keys and letters control the music rather than the form, exactly like the older versions of the app. To reach the other tabs, use the left and right arrows.

Library tab

The Library tab comes first and holds a tree called "Artists" containing your whole collection, arranged by artist, then album, then track. Expand an artist to see its albums, expand an album to see its tracks, and press enter or space on a track to play it. The tree opens with the track you are currently playing already selected, so you always know where you are. The app still opens focused on the Player tab.

Playlist tab

The Playlist tab comes right after Library and holds a tree called "Playlists". A playlist is your own list of tracks gathered from the library, in the order you choose. Expand a playlist to see its tracks, and press enter or space on a track to play it. Playing from here makes that playlist your current source, and the previous and next track keys then move through the playlist's order rather than through the album a track happens to live in.

While a playlist is playing, some keys change. The previous and next track keys step through the playlist, and G shuffles to a random track within it. The artist and album keys, and the by-artist and by-library shuffle keys, do not apply to a playlist, so each one tells you so instead. Playing any track from the Library tab returns you to the library, where all the keys work as usual. You create and manage playlists from the Actions tab, and five quick keys are listed under "Playlists" in the keyboard commands below.

Player tab

The Player tab is just the keyboard area, which keeps every live key described under "Keyboard commands" below. This is where you control playback, volume, pan, pitch, seeking, shuffling, the spoken readouts, the feedback sounds, the keys lock and the exit prompt. The list of common actions that used to share this tab now lives on its own Actions tab, described below.

Actions tab

The Actions tab holds a list called "shortcuts," a set of the most common actions you can arrow through and run with enter instead of remembering a key:

previous, which opens into track, album and artist, to step back by that amount.
play or pause, whose label follows what the music is doing.
next, which also opens into track, album and artist.

rewind, to seek backward in the track.
restart, to start the current track over.
fast forward, to seek forward in the track.

an A B loop section, with set A loop, set B loop, lengthen loop, shorten loop and clear AB loop, for the loop feature covered under "A-to-B loop" in the keyboard commands below.
reload session and save session, to return to or store your saved session, covered under "Saving your session" in the keyboard commands below.
playlist, which opens into the playlist actions: new playlist, add current track, add tracks, remove current track, remove tracks, rename playlist and delete playlist. New playlist, rename playlist and delete playlist act on a playlist you pick from a menu. Add current track and remove current track put the track you are playing into or out of a playlist you pick. Add tracks and remove tracks open a checkable list where you tick several at once, adding from your whole library or removing from the playlist's own contents.
shuffle, which opens into album, artist and library, to play a random track from that scope.

Controls tab

The Controls tab has three spin boxes, then three reset buttons:

Volume, in decibels, how loud the music plays, from 0 down to -100.
Pitch, how high or low it sounds, from 5 to 1000. Lower is deeper and slower. Higher is brighter and faster.
Pan, how far the sound sits to the left or right, from -100 to 100, with center balanced in both ears.

Each one is a spin box, so you can use the arrows or type a value and press enter. All three take whole numbers. Volume and pan accept a negative, typed with the minus first, while pitch is always positive. The spin boxes and the keyboard keys stay in step, so whichever you use, the other follows. After them, Reset volume, Reset pitch and Reset pan each snap their value back to its default.

Effects tab

The Effects tab lets you apply one audio effect to the music and shape it. Its controls, in order:

An effect type list: none, echo, reverb, lowpass, highpass, chorus, distortion, phaser or flanger. Choosing one loads its settings. Choosing none selects no effect.
A preset list for the chosen effect, starting with "custom", then "default", then any presets you have saved. It opens on "custom", which keeps whatever is in the sliders. Pick "default" or one of your own to load those settings.

A set of spin boxes for the chosen effect, which you can adjust with the arrows or by typing a value and pressing enter. The finer parameters accept decimals, like 2.25, and typed values stay within each effect's range. See the effect reference at the end of this file for what each one does.

Delete preset, Rename preset and Save preset buttons, for managing your own presets of the current effect.

Effects are turned on and off as a whole by holding shift and pressing E. A chosen effect is only audible while effects are on.

Preferences tab

The Preferences tab holds your settings. You first reach a tree of categories called Sections. Choose one and press Tab to step into its page of settings. Settings take effect as soon as you change them, so you can try them out, and a Save settings button, reachable from any category, keeps them for next time. If you change settings and do not save, they return to their last saved state the next time you open the app. You can also do that on demand: Shift plus S saves your settings, the same as the Save settings button, and Shift plus L, or the Reload settings button, reloads them, returning everything to the last saved state right away.

The categories and their settings:

General

Adjustment timer speed. How fast holding the volume, pan or pitch keys changes the value, from 50 to 500 milliseconds in steps of 50. These are the same values the up and down arrows set, and the default is 250.
Startup tab. Which tab the app opens on when you launch it. The choices are every tab, Library, Player, Actions, Controls, Effects and Preferences, and it starts on Player. Whatever you pick, the app opens there focused on that tab's main part, so Player lands on the keyboard area, Effects on the effect type list, and so on.

Ask to quit the app when pressing escape. When this is on, escape opens a menu asking whether to exit. When it is off, escape exits straight away.
Pause the music when pressing escape. When this is on, the music pauses while the exit menu is open and resumes when you close it. When it is off, the music keeps playing. This only matters while "ask to quit" is on, since that is when the menu appears.

Audio

Output device: which sound device the music plays through.
Master volume: the overall output level of the whole app, in decibels, separate from the music volume on the Controls tab.

Enable global audio effects. Turns the audio effects on or off for the whole app, the same as holding shift and pressing E. A chosen effect is only heard while this is on.
Enable global volume fading. When this is on, the music fades out by lowering its volume as you quit. When it is off, the music winds its pitch down instead.

Feedback

This category holds two checkable lists of the sounds the app plays as you use it. In each list, move with the arrows and press the space bar to turn an item on or off. Everything is on by default.

Adjustment sounds. The blips you hear when you change a value. The items are Pan, Pitch and Volume.

Track sounds. The blips you hear as you move through your music. Browse is the sound when you move between artists or albums. Play/pause is pausing and resuming. Previous/next is moving between tracks. Rewind/skip is seeking backward and forward. Shuffle is the shuffle keys.

Playback

This category expands into two sub-sections, General and Transitions.

General:

Seek amount: how far the Alt plus left and right arrows, and the rewind and fast forward items, jump. The choices are 1, 5, 10, 15, 20, 30, 45, 60 and 90 seconds. This is the same setting as Shift plus the number keys, and it starts at 5 seconds.

Play a random track on startup. This decides only which track the app opens on when you launch it, not what happens while you are playing or when a track finishes. When off, it opens on the last track you played, as it always has. When on, it instead opens on a random one: a random artist, then a random album, then a random track from it, while your saved volume, pan, pitch and effect still come back. Reloading your session with Control plus L still returns to your saved track. Off by default.

Transitions:

When a track ends in the library. Chooses what happens when the current track finishes while you are playing from the library, eleven choices in three families. Repeat: Repeat the track loops the current track, while Repeat the album, Repeat the artist and Repeat the library play in order through that scope and then wrap back to its start. Shuffle: Shuffle the album, Shuffle the artist and Shuffle the library play a random track from that scope each time, without end. Stop: Stop after the track, Stop after the album, Stop after the artist and Stop after the library play in order through that scope and then stop, saying track, album, artist or library finished. The default is Repeat the track, the way the app has always played. After it has stopped, press Space to replay that track, or an arrow or a shuffle key to move to another one. While paused, an arrow or a shuffle key changes the track but leaves it paused until you press Space.

When a track ends in a playlist. Chooses what happens when the current track finishes while you are playing from a playlist, three choices. Repeat the playlist plays through the playlist in order and wraps back to the start. Shuffle the playlist plays a random track from the playlist each time, without end. Stop after the playlist plays through in order and then stops, saying playlist finished. This list keeps its own choice, separate from the library one above, and each applies only to its own kind of playback.

Speech

This category expands into two sub-sections, General and Announcements.

General:

Configure voice: opens a dialog to choose whether to use your screen reader or a specific voice, and to set that voice's rate, pitch and volume. It has its own Save and Cancel buttons.
Preview voice: speaks a short line so you can hear the current voice.

Announcements:

Announce artist changes, Announce album changes and Announce track changes are each a list with four choices: Never, While browsing with the keys, When a track changes on its own, and Both. Never stays silent. While browsing with the keys speaks the new name as you move with the arrow ladder, artist on the left and right arrows, album on shift and the arrows, track on control and the arrows. When a track changes on its own speaks it when the app moves to a new track by itself, from a track-end transition or a playlist advancing. Both does each. The track list speaks on every automatic change, while the album and artist lists speak only when that level actually changes, so crossing into a new album or artist can add those. If more than one of them changes at once, they are spoken together as one phrase, each with its label, like track, then album, then artist. All three start on Off.

Announce volume changes: when on, the app speaks the new volume as you change it with the keys. Off by default.
Announce pitch changes: the same for pitch.
Announce pan changes: the same for pan.

These last three are separate from the V, N and H keys, which read the current volume, pan and pitch on demand and always work regardless of these settings.

Window

Mute the audio when the window is not focused: while another window has the focus the app goes silent, and the sound returns when you switch back to it.
Mute speech when the window is not focused: while another window has the focus the app stops speaking, and speech resumes when you switch back.

Pause the music when the window is not focused: while another window has the focus the music pauses, and it picks up from the same spot when you switch back.

Keyboard commands

These work while the Player tab's keyboard area is focused.

Volume:

E: increase the music volume by 1 decibel, held to repeat.
Q: decrease the music volume by 1 decibel, held to repeat.

W: increase the music volume by 5 decibels.
S: decrease the music volume by 5 decibels.

L: reset the music volume to its default.
V: announce the current music volume.

Pan:

D: move the pan toward the right by 1, held to repeat.
A: move the pan toward the left by 1, held to repeat.

C: move the pan toward the right by 5.
Z: move the pan toward the left by 5.

P: reset the pan to center.
N: announce the current pan.

Pitch:

I: increase the pitch by 1, held to repeat.
K: decrease the pitch by 1, held to repeat.

J: increase the pitch by 5.
F: decrease the pitch by 5.

T: reset the pitch to its default.
H: announce the current pitch.

Browsing your music:

Left arrow: go to the previous artist.
Right arrow: go to the next artist.

Shift plus left arrow: go to the previous album in the current artist.
Shift plus right arrow: go to the next album in the current artist.

Control plus left arrow: go to the previous track in the current album.
Control plus right arrow: go to the next track in the current album.

Shuffle:

O: play a random track from anywhere in your whole library.
R: play a random track from anywhere in the current artist.
G: shuffle to a random track in the current album.

Playlists:

Shift plus N: create a new playlist, asking you for a name.
Shift plus A: add the track you are playing to a playlist you pick.
Shift plus X: remove the track you are playing from a playlist you pick.

Shift plus R: rename a playlist you pick.
Shift plus D: delete a playlist you pick, after a yes or no confirmation.

Adding or removing several tracks at once is done from the playlist actions on the Actions tab. When you are playing from a playlist, the previous and next track keys step through the playlist, G shuffles within it, and the artist and album arrows and the R and O shuffle keys do not apply, so each one says why. Playing any track from the Library tab returns you to the library.

Playback and seeking:

Space: pause or resume the music, or restart the current track if it has stopped.
Alt plus R: restart the current track from the beginning.
Shift plus a number key, 1 through 9: set how far the seek keys jump. In order the amounts are 1, 5, 10, 15, 20, 30, 45, 60 and 90 seconds, so Shift plus 1 is 1 second and Shift plus 9 is 90 seconds. The app speaks the new amount, and it starts at 5 seconds. This affects the Alt plus left and right arrows and the rewind and fast forward items in the shortcuts list on the Actions tab.

Alt plus left arrow: seek backward in the current track by the seek amount.
Alt plus right arrow: seek forward in the current track by the seek amount.

Shift plus P: announce your position in the current track.

A-to-B loop:

Dash: set loop point A at the current spot.
Equals: set loop point B at the current spot and start the loop.
Backspace: speak the loop's start and end points.

Shift plus equals: lengthen the loop, moving its end one second later.
Shift plus dash: shorten the loop, moving its end one second earlier.
Shift plus backspace: clear the loop.

Saving your session:

Control plus S: save your session, the artist, album and track you're on, your volume, pan and pitch, and your current effect. The app says session saved.
Control plus L: reload your last saved session, returning to that track, those settings and that effect. The app says session reloaded.

The app opens on your last saved session each time you launch it. Saving is manual, so what is stored changes only when you press Control plus S or choose save session in the shortcuts list on the Actions tab.

Saving your settings:

Shift plus S: save your Preferences settings, the same as the Save settings button. The app says settings saved.
Shift plus L: reload your Preferences settings, the same as the Reload settings button, returning every setting to its last saved state and undoing anything you changed without saving. The app says settings reloaded.

Announcing the current selection:

Enter: announce everything at once, spoken as "Now playing:", "Paused:", or "Stopped:" then the track, the album and the artist.

Slash: announce the current artist, spoken as "Music artist," then the name.
Apostrophe: announce the current album, spoken as "Music album," then the name.
Semicolon: announce the current track, spoken as "Music track," then the name.

Effects:

Shift plus E: turn effects on or off.

The adjustment timer:

Up arrow: make adjustments slower, increasing the timer.
Down arrow: make adjustments faster, decreasing the timer.

M: announce the adjustment timer's value in milliseconds.

Locking and exiting:

Y: lock or unlock the keys. While locked, only Y and escape work.
Escape: open the exit menu, or exit straight away if you have turned off "ask to quit" in Preferences. Escape works from anywhere in the app, on any tab and any control, and even while the keys are locked. The one exception is while you are typing a value into a spin box, where the first escape clears what you typed and a second escape opens the menu.

Effect reference

Here is what each effect on the Effects tab does and what its sliders control. Only one effect can be active at a time, and switching to a different effect starts its sliders at their defaults.

Echo

Repeats the sound after a short delay, like a shout bouncing back in a canyon or an empty warehouse.

dry mix: the volume of the original, untouched sound. Turning it down pushes the sound off into the distance.
wet mix: the volume of the echoed repeats layered on top.

feedback: how many times the echo repeats. Low values give a single clean bounce. High values give many repeats that slowly fade.
delay: how long before the first echo is heard. Short delays feel like a small room. Long delays feel like a wide open space.

Reverb

Blends many tiny reflections into a smooth tail to recreate the natural ambience of a room. This is the most natural-sounding effect for indoor spaces.

dry mix: the volume of the original, untouched sound.
wet mix: the volume of the reverb tail mixed in. This one goes higher than on other effects so the reverb can fully wash over the music.

room size: how big the space feels, from a small closet up to a cathedral.
damping: how soft the walls are. Low values give a bright, reflective room. High values give a soft, muffled one.

width: how far the reverb spreads between your ears. Low keeps it centered. High spreads it wide.

Lowpass

Removes the high frequencies and lets the low ones through, for a muffled, dark sound, as if the music is distant or underwater.

frequency: the cutoff point. Sounds above it are reduced, so lower values muffle more heavily.
bandwidth: how gradually the cutoff kicks in, from a gentle fade to a sharper edge.
quality: a slight emphasis right at the cutoff. Low values stay flat and natural. Higher ones add a touch of color.

Highpass

The opposite of lowpass: it removes the low frequencies and lets the high ones through, for a thin, hollow, telephone-like sound.

frequency: the cutoff point. Sounds below it are reduced, so higher values thin the sound out more.
bandwidth: how gradually the cutoff kicks in, from a gentle fade to a sharper edge.
quality: a slight emphasis right at the cutoff. Low values stay flat and natural. Higher ones add a touch of color.

Chorus

Layers several slightly detuned copies of the sound together for a thick, shimmering, wide quality. Good for a magical, underwater or dreamlike feel.

dry mix: the volume of the original, untouched sound.
wet mix: the volume of the chorused layers mixed in.

feedback: how strong the effect is. Low values give a subtle shimmer. High values give a denser, swirling sound.

min sweep: the shortest point of the wobble.
max sweep: the longest point of the wobble. A bigger gap between min and max gives a wider sweep.

rate: how fast the wobble moves. Lower values undulate gently. Higher values wobble faster.

Distortion

Roughens and saturates the sound for a gritty, aggressive texture, well suited to anything that should feel harsh or electrical.

drive: how hard the sound is pushed. Low values add mild warmth. High values give heavy, grinding distortion.

dry mix: the volume of the original, untouched sound.
wet mix: the volume of the distorted sound mixed in.

feedback: feeds the distortion back into itself for a more extreme, unstable sound.
volume: the overall level after distortion. Since distortion tends to get louder, use this to bring the level back down.

Phaser

Sweeps a filter across the sound and mixes it back with the original, for a swirling, jet-like whoosh. Good for a supernatural or otherworldly feel.

dry mix: the volume of the original, untouched sound.
wet mix: the volume of the swept sound mixed in.

rate: how fast the swirl moves, from a slow creep to a rapid flutter.
depth: how wide the swirl is, from subtle to dramatic.

feedback: sharpens the effect, making it more metallic and resonant.
phase: where in the sweep the effect starts. The default works well for most uses.

Flanger

Similar to the phaser but with a more hollow, metallic, jet-engine-like sweep. For the classic flanger sound, keep both delay sliders low.

dry mix: the volume of the original, untouched sound.
wet mix: the volume of the flanged sound mixed in.

feedback: makes the sweep more hollow and metallic. High values give the most extreme character.

min delay: the shortest point of the sweep. Keep it low for a true flanger sound.
max delay: the longest point of the sweep. Keep it low too. A bigger gap between min and max gives a wider sweep.

rate: how fast the sweep moves, from a slow glide to a faster mechanical wobble.

Enjoy, and happy listening!
