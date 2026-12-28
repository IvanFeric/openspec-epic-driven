---
name: openspec-epic-management
description: Manage multi-change OpenSpec epics — plan and replan stories, track epic progress, and archive stories or epics through the archive workflows. Use when the user mentions an OpenSpec epic, epic propose, epic status, next story, available story, epic sync, epic replan, epic story archive, or epic archive.
license: MIT
compatibility: Requires OpenSpec CLI and the epic-driven schema.
metadata:
  author: Ivan Ferić
  version: "1.5"
---

# OpenSpec Epic Management

Manage an epic-driven planning change while preserving normal spec-driven child
changes for implementation.

## Invariants

- The epic is an OpenSpec change whose schema is `epic-driven`.
- Every implementation story is a separate `spec-driven` OpenSpec change.
- Never edit product code while operating on the epic.
- Never run apply, spec-sync (`/opsx-sync` / `openspec-sync-specs`), or verify
  against the epic change.
- Omitting the schema's `apply` block is not a CLI lock. Even if generic CLI
  instructions say the epic is ready for implementation, stop: only child
  `spec-driven` changes may be implemented.
- Story Index checkboxes are the progress source of truth: `[x]` means done
  and `[ ]` means not done. Do not inspect child archive state to override them
  during routine status or story selection.
- `/opsx-epic-archive-story` runs the normal archive workflow for a child and
  checks its Story Index box only after that archive succeeds.
- `/opsx-epic-sync` is legacy index housekeeping: it may add missing unchecked
  entries but must not derive or change existing checkbox states.
- `/opsx-epic-archive` offers to archive active stories with all tracked tasks
  complete before archiving the epic itself.
- Completed stories and stages are historical facts. Do not rewrite them.
- Active story scope changes belong in that child change via the normal
  `openspec-update-change` workflow.

## Store selection

If the user names a store (a store is a standalone OpenSpec repo registered on
this machine) or the epic lives in one, run `openspec store list --json` to
discover registered store ids, then pass `--store <id>` on the commands that
read or write specs and changes (`new change`, `status`, `instructions`,
`list`, `show`, `validate`, `archive`, `doctor`, `context`, `schemas`,
`view`). Once selected for the epic, treat `--store <id>` as sticky for epic
CLI calls. Every unscoped example of those commands below is shorthand: before
running it, append the flag. For example, run
`openspec status --change "<epic-name>" --json --store "<id>"`, not the
unscoped form. Other commands do not take the flag. Hints printed by commands
already carry the flag; keep it on follow-ups. Without a store, commands act on
the nearest local `openspec/` root.

Do not scan every registered store for epics unless the user asks. Resolve the
epic in the selected store or the nearest local root, same as other OpenSpec
skills.

### Per-story stores

A story may live in a different OpenSpec root than the epic. That is how one
initiative spans multiple repos.

- Optional field **Store**: a registered store id from `openspec store list --json`.
- Omit **Store** when the child change uses the same root as the epic.
- Child uniqueness is `(store-or-epic-root, Change name)`. Duplicate Change
  names are allowed only across different stores.
- When reading or writing a child (`list`, `status`, `new change`, propose,
  apply, archive), pass `--store "<story-store-id>"` if **Store** is set;
  otherwise use the epic's selected-root flags.
- If **Store** is set but that id is not registered, stop and report it. Do not
  guess a different store.
- NEXT-mode propose handoffs must include the story store when present, for
  example `/opsx-propose <child-change-name> --store <story-store-id>`.

## Select the epic

If the user names an epic, use it. Otherwise run:

```bash
openspec list --json
```

For each listed change in the selected root, inspect
`openspec status --change "<name>" --json` and filter by
`schemaName: epic-driven`; list output alone may not include the schema.
Auto-select only when exactly one exists or conversation context is unambiguous.
Otherwise ask the user.

Run:

```bash
openspec status --change "<epic-name>" --json
```

Confirm `schemaName` is `epic-driven`. Use `changeRoot`, `planningHome`,
`artifactPaths`, and `actionContext` from this output; do not assume paths.
Read every existing epic artifact from
`artifactPaths.<id>.existingOutputPaths`.

If planning is incomplete and the user did not ask for PROPOSE mode, report the
next ready artifact and recommend `/opsx-continue <epic-name>` or
`/opsx-epic-propose <epic-name>` to fill remaining artifacts. Do not infer
stories before `stories.md` exists.

## Parse stories

Read each `### Story <id>: <title>` block in `stories.md`.
Require these fields:

- Change
- Priority
- Depends on
- Outcome
- Acceptance signals
- Likely capabilities
- Parallel safe

Optional fields:

- Store (registered store id; default is the epic's OpenSpec root)

Parse the Story Index checkboxes:

```markdown
- [ ] <story-id>
- [x] <story-id>
```

A checked box is the authoritative completion signal. A missing index entry is
treated as unchecked until `/opsx-epic-sync` adds it.

Require a stage heading for every story and a priority of P0, P1, P2, or P3.
Stop and report malformed entries, duplicate IDs, duplicate child change names
in the same store, unknown dependencies, unknown store ids, or dependency
cycles. Do not guess around an invalid graph.

## Read progress and select work

Use the Story Index and dependency graph as the progress model:

- `[x]` is `done`; `[ ]` is unfinished. The earliest stage containing an
  unchecked story is the current stage.
- An unchecked story whose child is present in `openspec list --json` for its
  own root is `active`; do not query its status or task instructions in routine
  STATUS or NEXT mode.
- An unchecked story absent from that root's active-change list is `planned`.
- A planned story is `available` only in the current stage and when every
  dependency is checked `[x]`. Active stories are not candidates to start again.
- Query active-change inventories only for roots needed by unchecked stories;
  pass `--store` for each story's **Store**. Match the exact child change name.

Do not inspect archive directories, run `openspec status` for every child, or
request apply instructions just to derive routine progress. A checked box stays
done even if OpenSpec state appears inconsistent; an unchecked box stays
unfinished until the epic archive-story workflow checks it.

The epic-archive workflow is the exception: it may inspect task progress for
unchecked stories that have an active child, solely to identify finished,
unarchived stories to offer for archival. Use the child's reported paths and
`openspec instructions apply --change "<child-change>" --json` in that child's
root. A child with no tracked tasks is not considered finished by this check.

## Determine the current stage

The current stage is the earliest stage containing any story that is not `done`.
A later stage is locked until every story in every earlier stage is `done`.

A planned story is `available` only when:

- it belongs to the current stage;
- every story in `Depends on` has a checked box; and
- no active child change already uses its Change name in that story's root.

Order available stories by priority (`P0`, `P1`, `P2`, `P3`), then by their
document order. Parallel-safe is advisory: report it, but do not treat it as a
dependency.

If the current stage has no available story, explain the exact blockers. Do not
select work from a later stage to bypass them.

## PROPOSE mode

Create the epic (if needed) and generate `vision.md`, `roadmap.md`, and
`stories.md` in one planning pass. This workflow authorizes planning only.
Do not edit product code. Do not start a child story or apply anything.

1. If no input, ask what initiative to plan. Derive a kebab-case epic name.
2. Resolve store selection for the **epic** as in Store selection.
3. Always use `--schema epic-driven`:

   ```bash
   openspec new change "<epic-name>" --schema epic-driven
   ```

   If a change with that name already exists, ask whether to fill missing
   artifacts or pick a new name.
4. Loop artifacts in schema order (`vision`, then `roadmap`, then `stories`).
   For each missing artifact, run `openspec instructions <id> --change "<epic-name>" --json`,
   read dependency files from disk, and write `resolvedOutputPath`. Re-run
   `openspec status --change "<epic-name>" --json` after each write.
5. When writing `stories.md`, if the initiative spans multiple OpenSpec roots,
   run `openspec store list --json` and set **Store** on each story that is not
   in the epic's root. Ask which stories belong to which store when that would
   change delivery ownership. Omit **Store** when every child shares the epic
   root.
6. Include a Story Index with an unchecked box per new story ID. Do not inspect
   child archives or infer checked states during propose.
7. Show `openspec status --change "<epic-name>"` and stop.

Prompt: artifacts are ready for review. Next:
`/opsx-epic-status <epic-name>`, then `/opsx-epic-next <epic-name>`.
Incremental alternative remains `/opsx-new` + `/opsx-continue`.

## SYNC mode

Maintain missing Story Index entries. Do not implement, apply, run spec-sync,
or derive completion from child archive state.

1. Select the epic and parse stories.
2. Do not query child state or change any existing checkbox.
3. If the index is missing entries, append an unchecked line per missing story
   ID without changing titles, Change names, Store, or other body fields.
4. Summarize the entries added. Existing checkbox states remain authoritative.

Do not invent a second progress model (no in-progress checkboxes).

## STATUS mode

Show:

- epic store / OpenSpec root;
- current stage and its exit criteria;
- counts for done, active, available, and blocked stories (done comes from
  checked boxes; active is determined from the lightweight active-change list);
- each story's **Store** when set;
- each active child change by name, without querying its planning/task progress;
- available stories in selection order;
- blocked stories with unmet dependency IDs;
- unchecked stories with active children, which must be resumed rather than
  proposed again;

Do not write files in STATUS mode. Treat checked boxes as done and unchecked
boxes as unfinished; do not check archive state for drift.

## NEXT mode

Determine done, dependencies, and stage gates from Story Index checkboxes; use
the active-change inventory only to avoid recommending an existing child again.

If the user specifies a story ID, require it to exist and be available before
planning it. Otherwise explain its blockers or existing child state. Never
substitute a different story silently.

If the user asks only what to work on, recommend the first available story and
show other parallel-safe candidates. Include this ready-to-run handoff
(include `--store` when the story or epic uses one):

```text
/opsx-propose <child-change-name> [--store <story-store-id>] from epic <epic-name>, story <story-id>:
<story title, outcome, acceptance signals, likely capabilities, store, and constraints>
```

If the user explicitly asks to start a story, announce the selected story and
invoke the installed `openspec-propose` skill with that handoff, using the
story's store as the propose workflow's sticky store. Explicitly require
`--schema spec-driven` when it creates the child, and confirm the child's
`schemaName` with `openspec status` afterward. If it is not `spec-driven`, stop
and report the mismatch. Do not recreate or abbreviate its planning workflow.

Require the child proposal to begin with:

```markdown
> Parent epic: `<epic-name>`  
> Roadmap story: `<story-id>`  
> OpenSpec store: `<story-store-id-or-epic-root>`
```

The proposal workflow is planning-only. Never carry an implementation request
through it. After proposal, specs, design, and tasks are ready, stop and wait for
a separate `/opsx-apply <child-change-name>` (with the story `--store` when set).

## ARCHIVE STORY mode

Archive one child story and record its completion on the parent epic.

1. Select the epic, parse its stories, and require the supplied story ID to
   identify exactly one story. Resolve its **Store** (or the epic root).
2. Invoke the installed `opsx-archive` skill for that story's child change,
   using its store. Do not archive the epic in this mode.
3. Only after the child archive succeeds, set that story's Story Index box to
   `[x]`. If the index entry is missing, append it checked. Change no other
   story fields. If archive fails or is cancelled, leave the checkbox unchanged.
4. Report the archived child and updated epic index.

## ARCHIVE EPIC mode

Archive the epic through the installed `opsx-archive` skill. Before doing so,
offer to archive any active stories whose tracked tasks are all complete:

1. Select the epic and parse its stories. Use checkboxes to identify unfinished
   stories and active-change inventories to identify unchecked active children.
2. For those active children only, inspect apply task progress in their own
   roots. An active story is eligible for the offer only when it has tracked
   tasks and every tracked task is complete.
3. If eligible stories exist, ask whether to archive them as part of this epic
   archival. On approval, run ARCHIVE STORY for each accepted candidate so the
   normal child archive workflow runs and the corresponding boxes are checked.
   If declined, stop without archiving the epic.
4. Before archiving the epic, require every remaining listed story to be
   checked. An unchecked active story with incomplete tasks must be completed
   and archived separately. An unchecked planned story must first be explicitly
   removed through REPLAN; do not silently drop it.
5. Once all included stories are checked and the initiative success measures
   have been reviewed, invoke `opsx-archive` for the epic itself. Use the epic's
   selected store. Do not run spec-sync against the epic.

## REPLAN mode

Derive current state before proposing edits.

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

Show proposed changes and their impact on available work. After user confirmation,
invoke `openspec-update-change` for the epic and pass these constraints. If an
active child needs revision, handle it separately with `openspec-update-change`
in that story's store.

After edits, re-read `stories.md`, validate IDs, names, stores, references, and
cycles, then show the newly available stories.

## Handoff after a story

- Plan epic: `/opsx-epic-propose <epic-name>`
- Plan story: `/opsx-propose <child-change>` (add `--store` when the story has one)
- Refine: `/opsx-update <child-change>`
- Implement: `/opsx-apply <child-change>`
- Verify when installed: `/opsx-verify <child-change>`
- Archive story and check its box: `/opsx-epic-archive-story <epic-name> <story-id>`
- Archive epic: `/opsx-epic-archive <epic-name>`
- Maintain missing index entries: `/opsx-epic-sync <epic-name>`
- Reassess epic: `/opsx-epic-status <epic-name>`

Archive stories through `/opsx-epic-archive-story`, not manually through
`/opsx-archive`. Archive the epic through `/opsx-epic-archive` only after every
included story is checked or explicitly removed while still planned, and the
initiative success measures have been reviewed.
