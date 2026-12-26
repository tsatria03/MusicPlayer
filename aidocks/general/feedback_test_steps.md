---
name: feedback_test_steps
description: when a plan or section is ready to verify, present manual test steps as numbered "Test x of y", one per message, each with the action and the expected result (what to hear); ask if it passed and wait before the next
metadata:
  type: feedback
---

After a section is built and the dev has relaunched, verify it with explicit numbered test steps, not an informal "try this" list.

**Why:** the dev (2026-12-26): "Please show those checks as actual individual test steps. Like test x of x. Remember to do that for plans." This matches the sibling project's test protocol ([[reference_striderush]]).

**How to apply:**
- First give a brief preview: one line per test with its expected result, so the dev knows how many there are.
- Then deliver one step per message, headed "Test x of y", stating what to do and exactly what to hear or observe.
- End each step by asking whether it passed, and wait for the dev's answer before sending the next step.
- Keep each step to a single action where possible. The dev runs the app ([[feedback_dev_runs_and_builds]]); Claude never launches it.
- Record the outcome against the plan as tests pass.
