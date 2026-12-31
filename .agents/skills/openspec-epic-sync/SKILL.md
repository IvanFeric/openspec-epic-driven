---
name: openspec-epic-sync
description: Add missing Story Index entries to an OpenSpec epic. Use when an epic's stories.md has stories without Story Index checkboxes. Not the delta-spec sync workflow.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **SYNC** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/sync.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: The optional argument is the epic change name. Infer it only when
conversation context is unambiguous or exactly one active `epic-driven` change
exists in the selected root.

Treat existing Story Index checkboxes as authoritative. Add a missing story
entry as unchecked; do not change existing markers or other story fields. Never
run `openspec-sync-specs` (delta-spec merge) against the epic.
