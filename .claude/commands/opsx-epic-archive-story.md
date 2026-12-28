---
description: Archive an OpenSpec epic story and check its Story Index box
---

Read and follow `.agents/skills/openspec-epic-management/SKILL.md` in ARCHIVE STORY mode.

**Input**: Require the epic change name and story ID. Resolve the story's
**Store** when set; otherwise use the epic's selected OpenSpec root.

Invoke the installed `opsx-archive` skill for the child story. Only after that
archive succeeds, check the corresponding Story Index box. If archival fails or
is cancelled, leave the checkbox unchanged. Do not archive the epic in this
command.
