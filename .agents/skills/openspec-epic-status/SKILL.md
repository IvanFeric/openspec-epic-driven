---
name: openspec-epic-status
description: Show progress and available work for an OpenSpec epic. Use when the user asks where an OpenSpec epic stands, which stories are done, active, available, or blocked.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **STATUS** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/status.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: The optional argument is the epic change name. Infer it only when
conversation context is unambiguous or exactly one active `epic-driven` change
exists. Do not write files. Treat `[x]` as done and `[ ]` as unfinished. Do not
inspect child archive state or report checkbox drift.
