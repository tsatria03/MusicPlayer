---
name: feedback_ask_in_chat
description: always ask the dev questions in plain chat text, never with the multiple-choice question picker UI; and every question states what Claude recommends
metadata:
  type: feedback
---

When Claude needs a decision or clarification from the dev, ask it in plain chat text, and always say what Claude recommends. Never use the multiple-choice question picker (the AskUserQuestion tool).

**Why:** the dev (2026-12-25): "Please always ask questions in chat, never pickers." and "When you ask questions, tell me what you recommend." The dev prefers reading and answering questions inline, with Claude's opinion to react to rather than an open-ended ask.

**How to apply:** write the question as ordinary prose in the reply, one question at a time ([[feedback_working_style]]), and end it with a clear recommendation (for example "my recommendation is X, because ..."). A question without a recommendation is incomplete. Then let the dev answer in their own words.
