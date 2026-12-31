---
name: openspec-epic-next
description: Select or start the next dependency-ready story from an OpenSpec epic. Use when the user asks what to work on next in an epic, for the next or available story, or to start a story.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **NEXT** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/next.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Input**: Accept an optional epic name, story ID, the word `start`, and
`--preset <name>` to choose which linked preset the child uses. Without
`start`, recommend work and print the standard `/openspec-propose` handoff
(including `--store` when the story has one) without writing files. With
`start`, plan exactly one selected child story using the installed
`openspec-propose` skill, then stop before implementation. When the project
links presets, the child uses the default or named preset rather than
`--schema spec-driven`.
