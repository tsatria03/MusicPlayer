---
name: feedback_working_style
description: how the dev likes Claude to work on their NVGT projects: confirm before implementing, one question at a time with a recommendation, describe changes rather than pasting code in chat, end editing turns with a files-changed list, don't flag the flat indentation
metadata:
  type: feedback
---

These are the dev's cross-project working preferences, observed on the sibling project ([[reference_striderush]]) and offered here as the starting default. They are inferred, not yet restated by the dev for MusicPlayer, so adjust if the dev works differently here.

- Confirm before implementing. A design discussion or a question is a request for a plan, not a go-ahead. Settle the plan, then wait for the dev to say go.
- One question per turn, with a recommendation. Don't stack several questions in one message.
- Describe changes, don't paste code into chat. Explain what will change and where; make the edits in the files.
- For a multi-part change, lay out the parts first and build one per go-ahead.
- End a file-editing turn with a short "Files changed:" list and a note that the dev should relaunch to see the effect.
- Don't flag or reformat the code's indentation. Much of this codebase (especially music.nvgt and effects.nvgt) is written flat, with handlers at column zero; that is the dev's style, not a defect. Match the surrounding style when editing.
- Keep code comments short and undated; put decision history in aidocks, not in the code.

**Why:** the dev builds accessible audio software solo and reviews by listening and reading, so predictable, low-surprise turns and plain explanations serve them better than large code dumps or unprompted refactors.

**How to apply:** when a request is ambiguous, ask the single most useful question and recommend an answer; otherwise plan, confirm, then edit. See also [[feedback_commits_and_version]] and [[feedback_changelog_rules]].
