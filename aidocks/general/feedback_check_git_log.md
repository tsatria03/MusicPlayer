---
name: feedback_check_git_log
description: always check the git log for recent commits before acting, since the dev commits on their own; the git status in the session's opening context is a snapshot and goes stale
metadata:
  type: feedback
---

Always check the git log (git log --oneline) for recent commits before starting work, and again before anything that depends on the current state. The dev commits on their own, often between turns, so new commits appear that Claude did not make.

**Why:** the dev (2026-12-25): "Always check git for commits just encase." The git status provided in the session's opening context is a one-time snapshot that does not update during the conversation, so relying on it leads to acting on a stale picture (for example assuming work is uncommitted when the dev has already committed it).

**How to apply:**
- Run git log --oneline (and git status --short when it matters) at the start of a work session and before committing, editing shared history, or reporting what is or is not committed.
- Still commit only when asked, in the dev's message style ([[feedback_commits_and_version]]).
