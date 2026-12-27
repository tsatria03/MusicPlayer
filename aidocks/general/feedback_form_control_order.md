---
name: feedback_form_control_order
description: In an audio_form tab or page, order controls as inputs, then lists, then sliders, then checkboxes, then buttons; buttons always last (SimpleFighter convention, dev-confirmed 2026-12-27)
metadata:
  type: feedback
---

The dev's rule for laying out controls within an audio_form tab or page, confirmed against SimpleFighter on 2026-12-27: input boxes first, then lists, then sliders, then checkboxes, then buttons. Buttons always come last, with okay/cancel at the very end when present.

**Why:** it matches SimpleFighter's actual form convention. In effect_space the effect-type list and the preset list are both created before the parameter sliders, and the save/rename/delete/okay/cancel buttons come last. In game_menu's "arena setup" the lists lead and each volume slider is placed right after the list it belongs to, with okay/cancel last. This corrects an earlier note that put sliders before lists; lists come first. It still agrees with the sibling StrideRush, whose settings code states "lists come before checkboxes in a tab" and "checkboxes always come before buttons in a tab" ([[reference_striderush]]).

**How to apply:** when building any tab or treebook page in the forms rebuild ([[project_forms_build_plan]]), place lists above sliders above checkboxes above buttons. A slider that belongs to a specific list may sit directly after that list (SimpleFighter groups them by concept), but no free slider precedes the lists, and buttons are always last. MusicPlayer has no input boxes, so the rule reduces to lists, sliders, checkboxes, buttons. For the Effects tab this means the effect-type list, then the preset list, then the six parameter sliders, then the save/rename/delete buttons. See the forms design in [[project_forms_build_plan]] and the live key map in [[project_controls]].
