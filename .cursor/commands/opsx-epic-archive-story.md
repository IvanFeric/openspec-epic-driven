---
name: "/opsx-epic-archive-story"
id: "opsx-epic-archive-story"
category: "Workflow"
description: "Archive an OpenSpec epic story and check its Story Index box"
---

Use the `openspec-epic-management` skill in ARCHIVE STORY mode.

**Input**: Require the epic change name and story ID. Resolve the story's
**Store** when set; otherwise use the epic's selected OpenSpec root.

Invoke the installed `opsx-archive` skill for the child story. Only after that
archive succeeds, check the corresponding Story Index box. If archival fails or
is cancelled, leave the checkbox unchanged. Do not archive the epic in this
command.
