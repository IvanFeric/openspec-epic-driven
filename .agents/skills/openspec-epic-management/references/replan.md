# REPLAN mode

Derive current state before proposing edits: select the epic, parse its
stories, and read progress as in the shared rules.

Replanning may:

- clarify the vision without contradicting delivered outcomes;
- edit, add, reorder, split, or remove only planned stories;
- assign or change **Store** only on planned stories;
- edit only future roadmap stages;
- append replacement work for completed or active behavior;
- add newly discovered dependencies without creating a cycle.

Replanning must not:

- rename or delete a story with an active or archived child change;
- change **Store** or Change name on a story whose child already exists;
- mutate completed stages;
- silently change active child scope;
- mark progress by editing checkboxes (use ARCHIVE STORY after archiving a child).

Show proposed changes and their impact on available work. After user
confirmation, invoke `openspec-update-change` for the epic and pass these
constraints. It drafts each revision and writes only after confirmation; do not
bypass that. If an active child needs revision, handle it separately with
`openspec-update-change` in that story's store.

After edits, re-read `stories.md`, validate IDs, names, stores, references, and
cycles, then show the newly available stories. Ignore any handoff from
`openspec-update-change` that points the epic at apply or archive; the next
step is `/openspec-epic-status <epic-name>` or `/openspec-epic-next <epic-name>`.
