---
name: feedback_line_endings
description: keep CRLF line endings on .nvgt/.py/.txt/.bat/.ps1/.md/.ini (gitattributes pins them); create new files CRLF, preserve endings on edit, never run a tree-wide normalizer or sed -i
metadata:
  type: feedback
---

The repo's .gitattributes pins CRLF on *.nvgt, *.py, *.txt, *.bat, *.ps1, *.md, *.ini (and others). Create new files with CRLF, preserve the existing endings when editing, and never run a tree-wide line-ending normalizer.

**Why:** the engine's AngelScript compiler and the game-data parsers expect Windows line endings, and the dev keeps the whole tree CRLF deliberately (the .gitattributes comment says so). This matches the sibling project's explicit rule ([[reference_striderush]]).

**How to apply:** when a tool writes LF (most editors and the file tools do), convert the new or changed file back to CRLF before considering it done. Never use `sed -i` (it rewrites CRLF to LF, and `sed -i.bak` leaves backups), and never send a tentative shell command, since each call runs. Prefer the Read and Edit tools for small text changes.

When normalizing with a Python one-liner, read the file into a variable first, then open it for writing: `d = open(p).read(); ... open(p,'w').write(d)`. Never write `open(p,'w').write(open(p).read())` in one expression: Python evaluates the `open(p,'w')` (which truncates the file) before the inner read runs, so it reads an empty file and writes nothing. This emptied the Section 1 plan file on 2026-12-26 before it was caught and restored from git.
