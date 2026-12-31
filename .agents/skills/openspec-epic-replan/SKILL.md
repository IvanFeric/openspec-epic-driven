---
name: openspec-epic-replan
description: Revise future OpenSpec epic stages and planned stories from new learning. Use when delivery uncovers new information that changes an epic's roadmap or planned stories.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **REPLAN** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/replan.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: The argument should identify the epic and explain the new information
or desired roadmap change. Show proposed revisions first. Preserve completed
history and active child story scope, and require confirmation before writing.
**Store** on a story may change only while that story is still planned. Do not
edit Story Index checkboxes here; use `/openspec-epic-archive-story` after a
child is archived.
