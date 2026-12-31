---
name: openspec-epic-archive-story
description: Archive one OpenSpec epic story's child change and check its Story Index box. Use when a story's child change is finished and should be archived and recorded as done on its epic.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **ARCHIVE STORY** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/archive-story.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: Require the epic change name and story ID. Resolve the story's
**Store** when set; otherwise use the epic's selected OpenSpec root.

Invoke the installed `openspec-archive-change` skill for the child story. Only
after that archive succeeds, check the corresponding Story Index box. If
archival fails or is cancelled, leave the checkbox unchanged. Do not archive the
epic here.
