---
name: feedback_multiline_comment_style
description: long or multi-line code comments in the app's own .nvgt files are written as one /* */ block, not a stack of // lines; single-line and trailing inline // comments are fine
metadata:
  type: feedback
---

A comment that spans more than one line (or is otherwise long) is written as a single /* ... */ block, not as several stacked // lines.

**Why:** the dev (2026-12-26): asked to change a four-line stacked-// comment to "/* and */", and to change the other long comments too. This matches the sibling project's comment style ([[reference_striderush]]).

**How to apply:**
- For a comment covering more than one line, use one /* on the first line and */ at the end of the last line; keep the text, just drop the per-line // markers.
- Leave single-line full comments and short trailing inline comments (for example `m.add_item("yes"); // item 1`) as //.
- Watch the NVGT gotcha: an asterisk immediately followed by a slash inside /* */ closes the block early ([[project_nvgt_gotchas]]); do not let "*/" appear inside the comment text.
- This is for the app's own code (functions, globals, menus, the locally-written setupmenu); do not reformat the ported deps' upstream license headers.
- Converted on 2026-12-26: musicfuncts.nvgt, decpool.nvgt, music.nvgt, menus/menu.nvgt and deps/setupmenu.nvgt.
