---
name: feedback_test_steps
description: when a section is ready to verify, preview the tests (summary only, no real steps), then ask if the dev is ready before sending the actual numbered "Test x of y" steps one per message, each with action and expected result; ask if it passed and wait before the next
metadata:
  type: feedback
---

After a section is built and the dev has relaunched, verify it with explicit numbered test steps, not an informal "try this" list.

**Why:** the dev (2026-12-26): "Please show those checks as actual individual test steps. Like test x of x. Remember to do that for plans." and, refining it the same day: "Always ask for the actual test steps after you preview them. Do not put real tests in the section summaries." This matches the sibling project's test protocol ([[reference_striderush]]).

**How to apply:**
- First give a brief preview: one line per test with its expected result, so the dev knows how many there are. The preview is a summary only; it must NOT contain the actual step-by-step tests.
- Then ask whether the dev is ready for the test steps, and wait. Never deliver an actual test step in the same message as the preview.
- Only after the dev says they are ready, deliver one step per message, headed "Test x of y", stating what to do and exactly what to hear or observe.
- End each step by asking whether it passed, and wait for the dev's answer before sending the next step.
- Keep each step to a single action where possible. The dev runs the app ([[feedback_dev_runs_and_builds]]); Claude never launches it.
- Record the outcome against the plan as tests pass (pass/fail only), but keep the real step detail out of the plan's section summaries.
