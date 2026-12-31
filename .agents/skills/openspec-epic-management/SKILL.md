---
name: openspec-epic-management
description: Manage multi-change OpenSpec epics — plan and replan stories, track epic progress, and archive stories or epics through the archive workflows. Use when the user mentions an OpenSpec epic, epic propose, epic status, next story, available story, epic sync, epic replan, epic story archive, or epic archive. The openspec-epic-* skills load this skill for one mode.
license: MIT
compatibility: Requires OpenSpec CLI 2.3 or later, the epic-driven schema, and the core OpenSpec workflow skills.
metadata:
  author: Ivan Ferić
  version: "2.0"
---

# OpenSpec Epic Management

Manage an epic-driven planning change while preserving normal spec-driven child
changes for implementation.

## Modes

Each mode has a thin entry-point skill and a procedure in `references/`. When
this skill is invoked directly, select the mode from the user's request and ask
if it is unclear. Read only the selected mode's reference, together with the
shared rules in this file.

| Mode | Entry-point skill | Procedure |
|------|-------------------|-----------|
| PROPOSE | `openspec-epic-propose` | [references/propose.md](references/propose.md) |
| STATUS | `openspec-epic-status` | [references/status.md](references/status.md) |
| NEXT | `openspec-epic-next` | [references/next.md](references/next.md) |
| SYNC | `openspec-epic-sync` | [references/sync.md](references/sync.md) |
| REPLAN | `openspec-epic-replan` | [references/replan.md](references/replan.md) |
| ARCHIVE STORY | `openspec-epic-archive-story` | [references/archive-story.md](references/archive-story.md) |
| ARCHIVE EPIC | `openspec-epic-archive` | [references/archive-epic.md](references/archive-epic.md) |

## Invariants

- The epic is an OpenSpec change whose schema is `epic-driven`.
- Every implementation story is a separate `spec-driven` OpenSpec change. When
  the child's root links presets, the child uses a preset whose schema is
  `spec-driven` instead of `--schema spec-driven`, so the team's preset rules
  and lifecycle actions still apply.
- Never edit product code while operating on the epic.
- Never run apply, spec-sync (`openspec-sync-specs`), or verify against the
  epic change.
- Omitting the schema's `apply` block is not a CLI lock. Even if generic CLI
  instructions or another workflow say the epic is ready for implementation,
  stop: only child `spec-driven` changes may be implemented.
- Story Index checkboxes are the progress source of truth: `[x]` means done
  and `[ ]` means not done. Do not inspect child archive state to override them
  during routine status or story selection.
- ARCHIVE STORY runs the normal archive workflow for a child and checks its
  Story Index box only after that archive succeeds.
- SYNC is index housekeeping: it may add missing unchecked entries but must not
  derive or change existing checkbox states.
- ARCHIVE EPIC offers to archive active stories with all tracked tasks complete
  before archiving the epic itself.
- Completed stories and stages are historical facts. Do not rewrite them.
- Active story scope changes belong in that child change via the normal
  `openspec-update-change` workflow.
- Project context and lifecycle actions are project-provided instructions. They
  never override these invariants, the user's authorization, or a mode's
  planning boundary.

## OpenSpec workflow skills

Delegate child and archive work to the installed OpenSpec workflow skills by
name:

| Skill | Used for |
|-------|----------|
| `openspec-propose` | Plan a child story (NEXT with `start`) |
| `openspec-update-change` | Revise the epic (REPLAN) or an active child |
| `openspec-archive-change` | Archive a child (ARCHIVE STORY) or the epic (ARCHIVE EPIC) |
| `openspec-apply-change` | Implement a child; never the epic |
| `openspec-verify-change` | Verify a child when installed |
| `openspec-new-change`, `openspec-continue-change` | Optional incremental epic planning |

Users invoke a skill as `/<skill-name>` in most assistants (for example
`/openspec-propose`), `$<skill-name>` in Codex, or `/skill:<skill-name>` in
Kimi Code. Write handoffs in the slash form unless the user's assistant uses
another form. The `/opsx:*` and `/opsx-*` commands were removed in OpenSpec
2.0; never suggest them.

If a skill a mode needs is not installed, name it and stop instead of
improvising its workflow. Optional workflows are added with
`openspec config profile` followed by `openspec update`.

## Project check

Before the first step that writes anything (`openspec new change`, an artifact
file, a Story Index edit, or an archive), confirm the selected root exists: run
`openspec list --json` with the selected store flag. Read the JSON even if the
command exits non-zero.

- If an OpenSpec JSON error has `recovery: agent`, follow its `fix`, tell the
  user what you did, and retry. If `recovery: user`, stop and show the error
  and its fix.
- If `root` is an object, continue.
- If `"root": null`, stop before writing and ask whether to set up this project
  (`openspec init`), target a registered store (`--store <id>`), or stop. If
  the error says the project's `openspec/config.yaml` declares a store that
  cannot be resolved, show that error and its fix instead.

Never create `openspec/` as a side effect: do not run `openspec init` until the
user asks, and do not hand-create OpenSpec files.

## Store selection

If the user names a store (a store is a standalone OpenSpec repo registered on
this machine) or the epic lives in one, run `openspec store list --json` to
discover registered store ids, then pass `--store <id>` on the commands that
read or write specs and changes (`new change`, `status`, `instructions`,
`lifecycle actions`, `list`, `show`, `validate`, `archive`, `doctor`,
`context`, `schemas`, `view`). Once selected for the epic, treat
`--store <id>` as sticky for epic CLI calls. Every unscoped example of those
commands in this skill and its references is shorthand: before running it,
append the flag. For example, run
`openspec status --change "<epic-name>" --json --store "<id>"`, not the
unscoped form. Other commands do not take the flag. Hints printed by commands
already carry the flag; keep it on follow-ups. Without a store, commands act on
the nearest local `openspec/` root. When a store uses a dedicated checkout,
keep passing `--store`; the CLI resolves the checkout.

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
- Child handoffs must include the story store when present, for example
  `/openspec-propose <child-change-name> --store <story-store-id>`.

## Select the epic

If the user names an epic, use it. Otherwise run:

```bash
openspec status --all --json
```

Filter `changes` by `schemaName: epic-driven`. Auto-select only when exactly
one exists or conversation context is unambiguous. Otherwise ask the user.

Run:

```bash
openspec status --change "<epic-name>" --json
```

Confirm `schemaName` is `epic-driven`. Use `changeRoot`, `planningHome`,
`artifactPaths`, and `actionContext` from this output; do not assume paths.
Read every existing epic artifact from
`artifactPaths.<id>.existingOutputPaths`.

If planning is incomplete and the user did not ask for PROPOSE mode, report the
next ready artifact and recommend `/openspec-epic-propose <epic-name>`, or
`/openspec-continue-change <epic-name>` when installed, to fill remaining
artifacts. Do not infer stories before `stories.md` exists.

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
treated as unchecked until SYNC mode adds it.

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
unfinished until ARCHIVE STORY checks it.

ARCHIVE EPIC is the exception: it reads the `completedTasks` and `totalTasks`
counts that `openspec list --json` already reports for unchecked stories with
an active child, solely to identify finished, unarchived stories to offer for
archival.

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

## Handoffs

- Plan epic: `/openspec-epic-propose <epic-name>`
- Plan story: `/openspec-epic-next <epic-name> <story-id> start`, or
  `/openspec-propose <child-change>` with the NEXT handoff text (add `--store`
  when the story has one)
- Refine a child: `/openspec-update-change <child-change>`
- Implement: `/openspec-apply-change <child-change>`
- Verify when installed: `/openspec-verify-change <child-change>`
- Archive story and check its box: `/openspec-epic-archive-story <epic-name> <story-id>`
- Archive epic: `/openspec-epic-archive <epic-name>`
- Maintain missing index entries: `/openspec-epic-sync <epic-name>`
- Reassess epic: `/openspec-epic-status <epic-name>`
- Revise future plans: `/openspec-epic-replan <epic-name> <new information>`

Archive stories through `/openspec-epic-archive-story`, not directly through
`/openspec-archive-change`. Archive the epic through `/openspec-epic-archive`
only after every included story is checked or explicitly removed while still
planned, and the initiative success measures have been reviewed.
