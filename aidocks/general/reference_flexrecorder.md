---
name: reference_flexrecorder
description: apps/FlexRecorder is the dev's sibling NVGT app that uses audio forms well; the read-only model for MusicPlayer's forms exploration; shows the audio_form + tab panel + monitor loop + savedata pattern
metadata:
  type: reference
---

apps/FlexRecorder (C:\Users\tonys\OneDrive\Documents\github\tsatria03\apps\FlexRecorder) is another NVGT app by the same dev, a recorder, and the dev's concrete example of a form-based application. It is reference material for the forms exploration ([[project_forms_exploration_plan]]); read only, never modify it from here, and do not name it in MusicPlayer's committed code or docks (same rule as the other reference projects, [[reference_striderush]]).

What it shows:
- Same layout and deps as MusicPlayer (src/includes/main/deps with form.nvgt, instance.nvgt, speech.nvgt, token_gen.nvgt), plus savedata.nvgt (persistence), dlg.nvgt, keyhook.nvgt (global hotkeys) and recording.nvgt.
- The form-driven screen (menus/menu.nvgt, show_recording): a while(true) loop with a do_build flag that rebuilds the audio_form; a create_tab_panel ("Category": Player, Controls, Effects) with controls assigned via assign_to_tab; form.monitor() each frame; then reads get_slider / is_pressed / get_list_position and drives the sound engine; a list change triggers a rebuild; Escape leaves.
- A preferences form (prefsmenu): lists with item ids for channel, sample rate, quality and devices, Okay/Cancel buttons, and writepreffs() on Okay.
- Persistence: savedata.nvgt (Mason's class) serializes a dictionary to a file, with optional encryption; readpreffs/writepreffs load and store settings.
- main() installs the keyhook, shows the window, guards the single instance, creates its folders, reads prefs, then enters the form screen.

Use it to model the audio_form patterns, then write adapted code in MusicPlayer when a plan is approved; do not copy its recorder-specific logic or name it in committed files.
