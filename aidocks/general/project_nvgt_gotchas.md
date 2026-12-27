---
name: project_nvgt_gotchas
description: The NVGT/AngelScript traps that bite in this codebase (braceless if, reserved words, while(true) needs a trailing return, star-slash closes a block comment early, read a key once per frame, min/max/clamp are game-defined not built-in); fuller set in StrideRush
metadata:
  type: reference
---

MusicPlayer is written in NVGT (an AngelScript engine). These engine traps apply here as in the dev's other NVGT projects; the complete, battle-tested set lives in [[reference_striderush]]'s aidocks. The ones most likely to matter in this code:

- Braceless if holds exactly one statement. A braceless branch followed by a second statement orphans the else and breaks the compile. Much of music.nvgt uses braceless `if(...) feedbackpool.play_stationary(...)` one-liners, so be careful adding a second line to one.
- Reserved words: never name a variable out, in, inout, shared, final, from, or the same as a type (sound, any, joystick). This bites when adding globals to dec.nvgt.
- A non-void function that only returns inside a `while(true)` still needs a trailing return, or it fails to compile.
- Inside a `/* */` block comment, an asterisk immediately followed by a slash closes the comment early.
- Read a key once per frame and branch inside, rather than calling key_pressed twice for the same key in one frame. The loop already polls at a 5 ms wait.
- min, max and clamp are defined in extrafuncts.nvgt, NOT engine built-ins ([[project_code_map]]). Don't assume a helper name exists; verify it before use.

When in doubt about an NVGT or AngelScript detail, check the StrideRush aidocks' NVGT memories before guessing.
