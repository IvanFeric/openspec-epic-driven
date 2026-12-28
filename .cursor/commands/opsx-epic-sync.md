---
name: "/opsx-epic-sync"
id: "opsx-epic-sync"
category: "Workflow"
description: "Add missing OpenSpec epic story index entries"
---

Use the `openspec-epic-management` skill in SYNC mode.

**Store selection:** If the user names a store or the epic lives in one, run
`openspec store list --json` and pass `--store <id>` on epic CLI calls
(`status`, `list`, `show`, `validate`, `archive`, `doctor`, `context`,
`schemas`, `view`). Query each child in that story's **Store** when set;
otherwise use the epic's selected root. Do not run `/opsx-sync`
(delta-spec merge) against the epic.

**Input**: The optional argument is the epic change name. Infer it only when
conversation context is unambiguous or exactly one active epic-driven change
exists in the selected root.

Treat existing Story Index checkboxes as authoritative. Do not inspect child
archive state or change existing checkbox markers. Add a missing story entry as
unchecked; do not edit product code or other story fields.
