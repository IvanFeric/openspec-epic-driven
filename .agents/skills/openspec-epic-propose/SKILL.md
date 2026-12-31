---
name: openspec-epic-propose
description: Propose a new OpenSpec epic and generate its vision, roadmap, and stories in one step. Use when the user wants to plan a multi-change initiative or create an OpenSpec epic.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the openspec-epic-management skill.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

Run the OpenSpec epic workflow in **PROPOSE** mode:

1. Read the `openspec-epic-management` skill
   (`../openspec-epic-management/SKILL.md`) and follow its shared rules.
2. Follow `../openspec-epic-management/references/propose.md`.

If the `openspec-epic-management` skill is not installed, say so and stop; do
not improvise the workflow.

**Planning boundary**: This workflow creates epic planning artifacts only
(`vision.md`, `roadmap.md`, `stories.md`). Do not edit product code. Do not
propose, apply, or implement a child story in the same turn.

**Input**: The argument is the epic change name (kebab-case) or a description of
the initiative. Always create the change with `--schema epic-driven`. When
stories should land in other registered stores, record each story's **Store**
field while writing `stories.md`.
