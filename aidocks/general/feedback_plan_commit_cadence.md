---
name: feedback_plan_commit_cadence
description: When a feature gets a written plan, let the dev commit the plan before starting section 1, and let the dev commit after each section before starting the next (dev, 2026-12-29)
metadata:
  type: feedback
---

When a piece of work gets a written plan file, the cadence is:
- Write the plan, then stop and let the dev commit it before building section 1.
- After each section, stop and let the dev commit it before starting the next section.

**Why:** the dev commits in deliberate, separate steps and wants each unit (the plan, then each section) to land on its own, so the history is clean and they stay in control of what goes in when (dev, 2026-12-29). This is the plan-scale version of the per-section rhythm already used for multi-section builds ([[feedback_docks_section_last]]).

**How to apply:** after writing a plan, present it and wait; do not start section 1 until the dev says they committed it. After finishing a section (code or docks), present the files and wait for the dev's commit before the next section. This extends, and is consistent with, the "record means memory only, wait for the commit" rule ([[feedback_record_means_memory]]); here whole sections, not just memory, pause for the commit.
