---
name: feedback_record_means_memory
description: "Record it" means write memory only; do not do docks/version/other steps or move on until the dev has committed, unless told otherwise (dev, 2026-12-29)
metadata:
  type: feedback
---

When the dev says "record it" (or "record that", etc.), they mean update the aidocks memory only. Do not also write the changelog or readme, bump build/version.txt, or start the next piece of work.

**Why:** the dev commits in deliberate, separate steps and controls when each lands; jumping ahead to docks, the version bump, or new work puts uncommitted changes of different kinds in the tree at once and gets ahead of their commit rhythm ([[feedback_docks_section_last]], [[feedback_commits_and_version]]).

**How to apply:** on "record it", edit only aidocks files, then stop and let the dev commit. Do not move forward with anything else (docks, version, the next section, a new feature) until they have committed, unless they explicitly say to. This is distinct from a plan-section pass, where recording still means memory/plan only ([[feedback_record_on_pass]]).
