---
name: feedback_form_control_order
description: In an audio_form tab or page, order controls as inputs, then sliders, then lists, then checkboxes, then buttons (dev's general rule, 2026-12-26)
metadata:
  type: feedback
---

The dev's general rule for laying out controls within an audio_form tab or page: input boxes first, then sliders, then lists, then checkboxes, then buttons.

**Why:** it is the dev's consistent form-layout preference, and it makes every screen predictable to tab through. It also matches the sibling StrideRush's settings code, whose comments state "lists come before checkboxes in a tab" and "checkboxes always come before buttons in a tab" ([[reference_striderush]]).

**How to apply:** when building any tab or treebook page in the forms rebuild ([[project_forms_build_plan]]), place sliders above lists above checkboxes above buttons. MusicPlayer has no input boxes, so the rule reduces to sliders, lists, checkboxes, buttons, but the full order stands if an input is ever added. See the live key map and the forms design in [[project_controls]].
