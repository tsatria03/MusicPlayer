---
name: feedback_memory_folder_layout
description: Memories for MusicPlayer live in aidocks/, split into general/ (topics, conventions, references) and plans/ (feature plans); aidocks/memory.md is the index; CRLF line endings
metadata:
  type: feedback
---

Save every memory for this project in the project's own aidocks/ folder, not the harness's auto-memory directory. General topics (project facts, engine notes, conventions, feedback, references) go in aidocks/general/. Feature plans, finished or in progress, go in aidocks/plans/. aidocks/memory.md is the index for both.

**Why:** the dev asked for this on 2026-12-25 ("use the aidocks folder for all memories for this project... organized into general and plans"), pointing at StrideRush's aidocks as the model ([[reference_striderush]]). It matches how the dev keeps memory in a committed aidocks/ folder across their NVGT projects.

**How to apply:** write the file into the right subfolder, add a one-line pointer to aidocks/memory.md, and generate files with CRLF line endings, since .gitattributes pins .md to CRLF ([[feedback_line_endings]]). Note this project's index file is lowercase aidocks/memory.md (StrideRush uses MEMORY.md); keep using the name that already exists. See [[project_overview]].
