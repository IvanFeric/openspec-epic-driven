---
name: openspec-epic-archive
description: Archive an OpenSpec epic after offering to archive its finished stories. Use when every story in an epic is delivered and the epic itself should be archived.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **ARCHIVE EPIC** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/archive-epic.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: The optional argument is the epic change name.

Before archiving the epic, check only unchecked stories with active child
changes for completed tracked tasks, and offer to archive finished stories
through ARCHIVE STORY mode. Do not archive the epic unless all included stories
are checked or explicitly removed while still planned, and the initiative
success measures have been reviewed.
