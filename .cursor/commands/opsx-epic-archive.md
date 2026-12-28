---
name: "/opsx-epic-archive"
id: "opsx-epic-archive"
category: "Workflow"
description: "Archive an OpenSpec epic after offering to archive finished stories"
---

Use the `openspec-epic-management` skill in ARCHIVE EPIC mode.

Before archiving the epic, inspect only unchecked stories with active child
changes for completed tracked tasks. Offer to archive any finished,
unarchived stories through ARCHIVE STORY mode. Do not archive the epic unless
all included stories are checked or explicitly removed while still planned.
Invoke the installed `opsx-archive` skill for the epic itself only after those
conditions and the initiative success-measure review are satisfied.
