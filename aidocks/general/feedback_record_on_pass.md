---
name: feedback_record_on_pass
description: When the dev confirms a pass for a plan's section or sub-section, record it in that plan (mark it done) and refresh any stale memory, in the same turn, without being asked; a bare "pass" with no plan context is just a confirmation and does not trigger recording (dev, 2026-12-27)
metadata:
  type: feedback
---

When the dev says a test passed ("passed", "test passed", "tests passed", or anything similar) for work that belongs to a plan in aidocks/plans/ (a section or sub-section currently being built), treat it as an instruction to record, even if the dev does not add "record it": mark that section or sub-section done in the plan, refresh any memory the change made stale, and note it is ready for the dev's commit, all in the same turn.

**Why:** the dev wants plan progress captured as it happens, not only when they separately say "record it." It keeps the plan and memory in step with what has actually shipped.

**How to apply:** on a plan-related pass, update the plan (for example [[project_forms_build_plan]]) and any linked memory ([[project_code_map]], [[project_controls]], and so on) right away. This applies ONLY to plan work; a pass with no plan context (a one-off tweak, a quick fix outside any plan) is just a confirmation and needs no recording. Still never commit unless asked ([[feedback_commits_and_version]], [[feedback_working_style]]).
