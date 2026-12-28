---
name: feedback_commits_and_version
description: build/version.txt is the one version source (mirrored into version.nvgt, never hand-edit version.nvgt); commit only when asked, in the dev's own message style, co-author line allowed; check the latest commit before committing
metadata:
  type: feedback
---

## Version

build/version.txt is the single source of truth for the version. src/includes/version.nvgt is a generated mirror the launcher rewrites from it ([[project_launcher_and_cwd]]); never hand-edit version.nvgt. Bump version.txt together with opening a new changelog block ([[feedback_changelog_rules]]).

## Commits

**Why:** this follows the dev's established git habits on the sibling project ([[reference_striderush]]) and the attribution lines this environment provides; the dev's own recent MusicPlayer commits use short sentence-case messages ("Minor code enhancements.", "Major docks/repository enhancements.").

**How to apply:**
- Commit or push only when the dev asks, never on your own initiative. Check the latest commit (git log) before you do.
- Write the message in the dev's style: a short sentence-case summary, or a feature's changelog line.
- A Co-Authored-By line is allowed when this environment's attribution reminder provides one; it is allowed, not required, and never rewrite old commits to add one.
- The working branch is main. Do not commit the gitignored music library or the local DLLs ([[project_build_pipeline]]).
- When the uncommitted changes exceed 10 files, ask the dev whether they want the commit split before committing, and offer a grouping (dev, 2026-12-28). A natural split: feature code plus the version bump; the release pipeline (build/); the Claude docks (CLAUDE.md plus aidocks). The dev's seen groupings and summaries: "Major preference tab enhancements." (feature), "Major build enhancements." (build/pipeline), "Major dock enhancements." (the Claude docks).
- Never commit the player docks (mpl/docks: changelog.txt, readme.txt, todo list.txt); the dev always commits those themselves (dev, 2026-12-28). Claude edits them as normal, then leaves them out of its commits for the dev to handle.

Confirm with the dev how they tag and release MusicPlayer before assuming the sibling project's tag/release scheme applies.
