---
name: feedback_claudemd_length
description: Keep CLAUDE.md a lean dispatcher under 10,000 characters; detail goes in aidocks memory files, version history in project_version_history
metadata:
  type: feedback
---

Keep CLAUDE.md a lean dispatcher under 10,000 characters: what the app is, layout, running, and one trigger line per load-bearing rule pointing at a [[memory]] in aidocks/. Move detail out of it rather than expanding it. CLAUDE.md here is well within the limit (5,660 bytes as of 2026-12-30).

When a version block closes, its summary goes in [[project_version_history]], never in CLAUDE.md; CLAUDE.md names only the current version, mirroring the number from build/version.txt ([[feedback_commits_and_version]]).

**Why:** CLAUDE.md loads every session; memory files load on demand. This is one of the dev's cross-project conventions, adopted from StrideRush ([[reference_striderush]]).

**How to apply:** add a pointer line to aidocks/memory.md for every new memory ([[feedback_memory_folder_layout]]).
