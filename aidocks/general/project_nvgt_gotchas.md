---
name: project_nvgt_gotchas
description: The NVGT/AngelScript traps that bite in this codebase (braceless if, reserved words, while(true) needs a trailing return, star-slash closes a block comment early, read a key once per frame, min/max/clamp are game-defined not built-in); fuller set in StrideRush
metadata:
  type: reference
---

MusicPlayer is written in NVGT (an AngelScript engine). These engine traps apply here as in the dev's other NVGT projects; the complete, battle-tested set lives in [[reference_striderush]]'s aidocks. The ones most likely to matter in this code:

- Braceless if holds exactly one statement. A braceless branch followed by a second statement orphans the else and breaks the compile. Much of music.nvgt uses braceless `if(...) feedbackpool.play_stationary(...)` one-liners, so be careful adding a second line to one.
- Reserved words: never name a variable out, in, inout, shared, final, from, or the same as a type (sound, any, joystick). This bites when adding globals to dec.nvgt, and it bit the 3.1 list_tracks helper in musicfuncts.nvgt, whose local result array was first named `out` and failed to compile ("reserved keyword 'out'"); renamed to result.
- NVGT's mutating array methods are snake_case, not AngelScript's camelCase: append with `array.insert_last(x)`, not insertLast (insertLast fails to compile). Assume snake_case for the others too (insert_at, remove_at, remove_last) and verify. The read-only calls used elsewhere in this code keep their plain names: `.length()`, `.find()`, `.sort()`. This bit the 3.1 list_tracks helper right after the `out` rename.
- The engine's natural_number_sort comparator (passed to a string array's sort) crashes with an index-out-of-bounds when the array is empty, because the sort underflows on zero elements. Never call arr.sort(natural_number_sort) directly; sort through the wrapper sort_naturally(arr) in functions/extrafuncts.nvgt, which guards the length first (`if(arr.length() > 1) arr.sort(natural_number_sort);`). A misorganized library (an artist with no albums, or an album with no tracks) hit this in the Library tree build at launch; the fix routed every sort through sort_naturally across musicfuncts.nvgt, music.nvgt and menu.nvgt (3.1). The trap was sorting a list before checking it is empty, which several playback helpers did.
- A non-void function that only returns inside a `while(true)` still needs a trailing return, or it fails to compile.
- Inside a `/* */` block comment, an asterisk immediately followed by a slash closes the comment early.
- Read a key once per frame and branch inside, rather than calling key_pressed twice for the same key in one frame. The loop already polls at a 5 ms wait.
- min, max and clamp are defined in extrafuncts.nvgt, NOT engine built-ins ([[project_code_map]]). Don't assume a helper name exists; verify it before use.
- audio_form (deps/form.nvgt) ties focusability to tab visibility: f.focus(control) refuses a control on a tab that is not currently shown (returns false, and our code does not check it, so it fails silently). To open on any tab but the first, set the tab panel with f.set_list_position(tabs, n) and call f.update_tab_visibility() before focusing a control on it; focusing alone does not switch the visible tab. This bit the 3.0 Library-first move (show_player in menus/menu.nvgt): the launch focus landed on Library until the position and visibility were set first.
- The initial focus announcement at app launch is lost if it is spoken before the monitor loop: the window-open sequence swallows that single speak (navigation works because monitor speaks on each Tab). Set the starting focus silently (f.focus_silently) before the loop so the display is right, then announce it with a one-shot f.focus on the first monitored frame, when the window is live. show_player does this to announce the Startup tab's control (3.0); before the fix the app said nothing about where you were at launch.

When in doubt about an NVGT or AngelScript detail, check the StrideRush aidocks' NVGT memories before guessing.
