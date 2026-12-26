---
name: feedback_test_steps
description: test steps are optional; preview the tests (summary only, no real steps) and say they are optional, then ask if the dev wants them; if the dev doesn't ask for them, assume they tested it themselves and record a pass; deliver wanted steps one per message as "Test x of y" with action and expected result; flag any mandatory test and why
metadata:
  type: feedback
---

After a section is built and the dev has relaunched, verify it with explicit numbered test steps, not an informal "try this" list.

**Why:** the dev (2026-12-26): "Please show those checks as actual individual test steps. Like test x of x. Remember to do that for plans."; then "Always ask for the actual test steps after you preview them. Do not put real tests in the section summaries."; then "if I don't answer your test steps question, asoom that I already tried testing the app behaviors already. Make testing steps optional, and tell me if they are. If a certain test is manditory, then tell me that too." This matches the sibling project's test protocol ([[reference_striderush]]).

**How to apply:**
- First give a brief preview: one line per test with its expected result, so the dev knows how many there are. The preview is a summary only; it must NOT contain the actual step-by-step tests.
- Test steps are optional. Say so in the preview, and ask whether the dev wants them. Never deliver an actual test step in the same message as the preview.
- If the dev does not ask for the steps (they answer with something else, say "passed", or move straight on), assume they tested the behavior themselves and record a pass; do not re-ask or push the steps.
- Only when the dev wants them, deliver one step per message, headed "Test x of y", stating what to do and exactly what to hear or observe; end each by asking whether it passed, and wait before the next.
- If a particular test is mandatory (not safe to skip), say so and why, so the dev knows that one is not optional.
- Keep each step to a single action where possible. The dev runs the app ([[feedback_dev_runs_and_builds]]); Claude never launches it.
- Record the outcome against the plan as tests pass (pass/fail only; a dev's own "passed" counts), but keep the real step detail out of the plan's section summaries.
