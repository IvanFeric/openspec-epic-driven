# Epic-Driven OpenSpec

An [OpenSpec](https://github.com/Fission-AI/OpenSpec) community schema and companion
agent skills for planning a complex initiative as a staged roadmap and delivering
it through independently reviewable, story-sized changes.

**One epic plans the initiative; child changes deliver it.** The epic produces
`vision.md`, `roadmap.md`, and `stories.md`. Each selected story follows the
existing `spec-driven` workflow: proposal, delta specs, design, tasks,
implementation, verification, and archive.

## How it works

```text
Explore -> Epic planning -> Select a ready story -> Normal story workflow
                  ^                                        |
                  +------ Archive, reassess, replan <------+

Epic artifacts:  vision -> roadmap -> stories
Child artifacts: proposal -> specs / design -> tasks
```

OpenSpec schemas describe artifact dependencies **within one change**. The
companion skills add the thin cross-change layer: story dependencies, stage
gates, selection, progress, and replanning. OpenSpec remains the system of record;
there is no separate implementation engine or project-management database.

The epic schema deliberately has **no `apply` phase**. Product code changes only
through child changes, and their capability specs merge into `openspec/specs/`
through the normal archive workflow. Keep the epic active while its children
are delivered.

**This is a workflow boundary, not a CLI lock.** OpenSpec can report a schema
without an `apply` block as ready to apply, and generic skills may suggest
`openspec-apply-change` afterwards. Do not apply the epic regardless of that
output; the companion skills explicitly forbid it.

## Requirements

- OpenSpec CLI **2.3 or later**. The epic workflows use `openspec instructions
  create`, lifecycle actions, and the skill names introduced in 2.0. Schema
  commands are experimental, so pin your team's CLI and revalidate after
  upgrades. Using OpenSpec 1.x? See [Upgrading from 1.x](#upgrading-from-1x).
- An initialized OpenSpec project with **`spec-driven` as its default schema**,
  or whose first linked [preset](#presets) uses `spec-driven`.
- The core OpenSpec workflow skills: `openspec-propose` for child planning,
  `openspec-update-change` for replanning, and `openspec-apply-change` and
  `openspec-archive-change` for delivery.
- Optionally `openspec-new-change` and `openspec-continue-change` for
  incremental epic planning, and `openspec-verify-change` for child
  verification.
- An assistant that reads skills from `.agents/skills/`, or from its own skills
  folder (for example `.claude/skills/` for Claude Code).
- For cross-repository stories, registered stores (`openspec store list --json`
  and `--store`). Local-only use needs no stores.

## Repository layout

This is a copyable community bundle, not an OpenSpec core modification or an
automatically installed plugin.

```text
openspec-epic-driven/
|-- README.md
|-- LICENSE
|-- openspec/
|   `-- schemas/
|       `-- epic-driven/
|           |-- schema.yaml
|           `-- templates/
|               |-- vision.md
|               |-- roadmap.md
|               `-- stories.md
|-- .agents/skills/
|   |-- openspec-epic-management/
|   |   |-- SKILL.md
|   |   `-- references/
|   |       |-- propose.md
|   |       |-- status.md
|   |       |-- next.md
|   |       |-- sync.md
|   |       |-- replan.md
|   |       |-- archive-story.md
|   |       `-- archive-epic.md
|   |-- openspec-epic-propose/SKILL.md
|   |-- openspec-epic-status/SKILL.md
|   |-- openspec-epic-next/SKILL.md
|   |-- openspec-epic-sync/SKILL.md
|   |-- openspec-epic-replan/SKILL.md
|   |-- openspec-epic-archive-story/SKILL.md
|   `-- openspec-epic-archive/SKILL.md
`-- examples/notification-platform/proposal.md
```

`openspec-epic-management` holds the shared rules: invariants, store
selection, epic selection, story parsing, and the progress model. Each mode's
procedure lives in its `references/` folder and is read only when that mode
runs. The seven `openspec-epic-*` skills are thin entry points, one per mode,
matching the one-skill-per-workflow layout of OpenSpec 2.x. The example
proposal is illustrative, not an active change or another template.

## Install

1. Check `openspec --version` (2.3 or later). Run `openspec init` in the target
   project if it does not already use OpenSpec.
2. Copy [`openspec/schemas/epic-driven/`](openspec/schemas/epic-driven/) into the
   target project's `openspec/schemas/epic-driven/`.
3. Copy all eight `.agents/skills/openspec-epic-*` folders into the target
   project's `.agents/skills/`. Keep them together: the entry-point skills read
   `../openspec-epic-management/`.
4. If your assistant reads skills from its own folder instead of
   `.agents/skills/`, copy the same eight folders there as well. For Claude
   Code that is `.claude/skills/`. OpenSpec's
   [supported tools](https://openspec.dev/docs/supported-tools) page lists
   each assistant's folder. Cursor, Codex, and GitHub Copilot read
   `.agents/skills/` directly.

Copy only the named folders; do not replace existing skills directories or
unrelated workflows. `openspec update` refreshes only OpenSpec's own skills
and leaves the `openspec-epic-*` folders alone; update them by copying a newer
release of this bundle.

The bundle is project-scoped: the schema lives in the project, so install the
skills there too, even if your OpenSpec workflow skills are installed globally.

Retain the core workflows. To enable the optional incremental planning and
verify workflows:

```sh
openspec config profile
openspec update
```

Select `new`, `continue`, and `verify` as needed. Profile selection is
machine-global; `openspec update` refreshes generated skills in the current
project.

Keep this setting in the target project's `openspec/config.yaml`, preserving its
other context, rules, and lifecycle actions:

```yaml
schema: spec-driven
```

Validate installation from the target project root:

```sh
openspec schema validate epic-driven
openspec schema which epic-driven
openspec schemas
```

`schema which` should resolve to the copied project bundle. Select `epic-driven`
explicitly only for epic changes; **do not make it the project default**.

The examples below use the slash form most assistants use. In Codex use
`$openspec-epic-next`, in Kimi Code `/skill:openspec-epic-next`, and elsewhere
ask the assistant to use the skill by name.

## Usage

### Plan an epic

Explore the initiative, then propose all three epic artifacts in one planning
pass:

```text
/openspec-explore notification-platform
/openspec-epic-propose notification-platform
```

This creates an `epic-driven` change and writes vision, roadmap, and stories.
Review the artifacts before selecting implementation work. Proposal is
planning-only: it neither starts a child nor edits product code.

For incremental planning, use the optional built-in workflows instead:

```text
/openspec-new-change notification-platform --schema epic-driven
/openspec-continue-change notification-platform
/openspec-continue-change notification-platform
/openspec-continue-change notification-platform
```

Each continue invocation creates the next artifact: vision, then roadmap, then
stories. When the last one is done, continue may suggest applying the change;
ignore that for an epic and move on to `/openspec-epic-status`.

### Select and plan one story

```text
/openspec-epic-status notification-platform
/openspec-epic-next notification-platform
/openspec-epic-next notification-platform E1-S1 start
```

Without `start`, NEXT recommends available work and prints a ready-to-run
`/openspec-propose` handoff without writing files. With `start`, it delegates
exactly one available story to the installed `openspec-propose` skill. The
resulting child uses `spec-driven` (through the project's linked preset when it
has one; see [Presets](#presets)), retains a parent-epic/story reference in its
proposal, and stops before implementation. Add `--preset <name>` to choose a
different linked preset for the child.

### Deliver and reassess

For a child named `establish-preferences`:

```text
/openspec-apply-change establish-preferences
/openspec-verify-change establish-preferences
/openspec-epic-archive-story notification-platform E1-S1
/openspec-epic-status notification-platform
```

Use verify when installed. Archive each story with
`/openspec-epic-archive-story <epic> <story-id>` rather than invoking
`/openspec-archive-change` on the child directly. It runs the normal archive
workflow and checks the Story Index box only after the child archive succeeds.
The checkbox is the completion source of truth for status, stage gates, and
story selection; routine epic status and next do not inspect each child's
archive or task state. `/openspec-epic-sync` is housekeeping that only adds
missing unchecked index entries; it does not reconcile existing boxes. It is
**not** `/openspec-sync-specs`, which merges delta specs and must not run
against the epic.

After all included stories are checked (and the initiative success measures
reviewed), archive the epic:

```text
/openspec-epic-archive notification-platform
```

Before archiving the epic, it reads the task counts from `openspec list --json`
for active unchecked stories and offers to archive those with every tracked
task complete. An unfinished active story must be completed and archived
separately; an unfinished planned story must be explicitly removed through
REPLAN.

When delivery changes future plans:

```text
/openspec-epic-replan notification-platform provider selection must precede templates
```

REPLAN shows the proposed changes and requires confirmation. It may edit planned
stories and future stages, but preserves active child scope and completed history.
Refine active child scope separately through `/openspec-update-change <child-change>`.

### The `openspec` router

OpenSpec 2.2+ installs an `openspec` router skill that answers plain-language
requests. Its routing table covers only OpenSpec's own workflows, so it does not
hand off to the epic skills. Invoke the `openspec-epic-*` skills directly, or ask
your assistant in plain language ("what's the next story in the
notification-platform epic?"); the skill descriptions let it pick the right one.

## Artifacts and story contract

| Artifact | Purpose |
|----------|---------|
| [`vision.md`](openspec/schemas/epic-driven/templates/vision.md) | Problem, consumers, measurable outcomes, scope, constraints, assumptions, and success measures |
| [`roadmap.md`](openspec/schemas/epic-driven/templates/roadmap.md) | Incremental, demonstrable stages with dependencies, exit criteria, and what each stage unlocks |
| [`stories.md`](openspec/schemas/epic-driven/templates/stories.md) | Story Index and ordered, dependency-aware candidates for child changes |

Each `### Story <id>: <title>` block belongs to a stage and has a stable ID,
unique kebab-case **Change** name, **Priority** (`P0` through `P3`), **Depends on**
IDs (or `none`), **Outcome**, **Acceptance signals**, **Likely capabilities**, and
**Parallel safe** note. Optional **Store** selects a registered OpenSpec root.
Design decisions and implementation task lists belong in the child, not the epic.

Duplicate IDs, duplicate child names within a root, unknown dependencies, unknown
store IDs, and dependency cycles stop selection rather than being guessed around.
Keep IDs, child names, and stores stable once a child exists.

## Checkbox status and stage gates

| State | Evidence used for routine epic status and selection |
|-------|------------------------------------------------------|
| `planned` | Story box is unchecked and no matching active child appears in `openspec list --json` |
| `active` | Story box is unchecked and a matching active child appears in `openspec list --json` |
| `done` | Story Index box is checked |

The **current stage** is the earliest stage with an unchecked story. Later
stages stay locked until every story in every earlier stage is checked. A
planned story is **available** only in the current stage, with all dependencies
checked and no matching active child. Order available stories by priority,
then document order. Parallel safety is advisory, not an extra dependency.

STATUS is read-only and uses checkbox state plus a lightweight active-child
inventory; it does not query each child's tasks or check for checkbox drift.
Story archive commands own checkbox writes. `/openspec-epic-sync` only fills
missing index entries and does not change existing markers. Stage exit criteria
remain review criteria; the Story Index is the progress source of truth.

## Lifecycle actions

OpenSpec 2.3 added [lifecycle actions](https://openspec.dev/docs/lifecycle-actions):
project-configured agent instructions that run before or after creating,
applying, or archiving a change. The epic workflows honor them like any other
change:

- `/openspec-epic-propose` runs `openspec instructions create --json` and
  handles `change.create.before` and `change.create.completed` actions around
  creating the epic. A `lifecycleError` stops it before any file is written.
- Child stories are created, applied, and archived through the normal OpenSpec
  skills, so their actions run as usual.
- `/openspec-epic-archive-story` and `/openspec-epic-archive` archive through
  `openspec-archive-change`, so `change.archive.*` actions run for each story
  **and** for the epic itself.

Write archive actions that make sense for an epic too, or have them check the
change's schema. Actions never override the epic boundaries: no action can make
the epic applicable or check Story Index boxes on its own. Inspect configured
actions with `openspec lifecycle actions`.

## Presets

OpenSpec 2.4 added [presets](https://openspec.dev/docs/presets): a shared
schema plus rules, context, operation guidance, and lifecycle actions, linked
from `openspec/config.yaml`. A new change uses the first linked preset, unless
it names another with `--preset` or opts out of presets with `--schema`.

The epic workflows handle presets as follows:

- **Child stories keep the team preset.** When the child's root links presets,
  `/openspec-epic-next ... start` creates the child through the default preset
  (or the one named with `--preset`) instead of `--schema spec-driven`, so the
  preset's rules and lifecycle actions still apply. It then confirms the child's
  schema is `spec-driven` and stops if the preset uses another schema.
- **The epic never uses a preset.** `/openspec-epic-propose` always creates it
  with `--schema epic-driven` and loads only the project's own context and
  lifecycle actions, so implementation-focused preset actions don't run on the
  epic.

Don't make a preset with the `epic-driven` schema a project's first preset:
every plain `openspec new change` and `/openspec-propose` would then create an
epic. This bundle is distributed by copying, not as a preset collection.

## Multiple repositories and stores

Without a store selection, use the nearest local `openspec/` root. If the epic
lives in a registered store, discover it with `openspec store list --json` and
keep `--store <id>` on the epic's supported CLI calls.

Set a story's optional **Store** field only when it targets a different root;
otherwise it inherits the epic's root. Child identity is
`(store-or-epic-root, change name)`, so the same child name may appear in different
stores but not twice in one root. Unknown stores are a hard stop. Do not scan all
registered stores unless requested.

Propose, inspect, apply, and verify each child in **its own** store, passing
that story's `--store` through the normal workflow. Archive it through the epic
archive-story skill:

```text
/openspec-propose email-provider-adapter --store delivery-service
/openspec-apply-change email-provider-adapter --store delivery-service
/openspec-epic-archive-story notification-platform E1-S2
```

Stores that use a [dedicated checkout](https://openspec.dev/docs/stores)
(OpenSpec 2.4) need nothing extra: keep passing `--store` and the CLI resolves
the checkout. Install the epic schema in the root where epic planning occurs,
and ensure every child root provides the normal `spec-driven` workflow.

## Worked example

In Stage 1 of a notification platform:

```text
E1-S1 establish-preferences --+
                            +--> E1-S3 notification-api
E1-S2 email-provider-adapter-+
```

E1-S1 and E1-S2 have no dependencies and may be parallel-safe. NEXT recommends the
higher-priority candidate, breaking ties by document order. E1-S3 remains blocked
until both foundations' boxes are checked; archiving either through
`/openspec-epic-archive-story` checks its box and can make E1-S3 available.

See the extracted [child proposal excerpt](examples/notification-platform/proposal.md)
for the parent-epic, story-ID, and root traceability header.

## Upgrading from 1.x

OpenSpec 2.0 removed every `/opsx:*` and `/opsx-*` command in favor of skills,
and this bundle follows suit:

| 1.x bundle | 2.x bundle |
|------------|------------|
| `/opsx-epic-propose` | `/openspec-epic-propose` |
| `/opsx-epic-status` | `/openspec-epic-status` |
| `/opsx-epic-next` | `/openspec-epic-next` |
| `/opsx-epic-sync` | `/openspec-epic-sync` |
| `/opsx-epic-replan` | `/openspec-epic-replan` |
| `/opsx-epic-archive-story` | `/openspec-epic-archive-story` |
| `/opsx-epic-archive` | `/openspec-epic-archive` |
| `/opsx-propose`, `/opsx-apply`, `/opsx-archive`, ... | `/openspec-propose`, `/openspec-apply-change`, `/openspec-archive-change`, ... |

1. Upgrade the CLI to 2.3 or later and run `openspec update` in the project
   ([Upgrade to 2.0](https://openspec.dev/docs/upgrade-to-2)).
2. Delete the old adapters, which `openspec update` does not remove:
   `.claude/commands/opsx-epic-*.md`, `.cursor/commands/opsx-epic-*.md`, and
   `.github/prompts/opsx-epic-*.prompt.md`.
3. Delete `.github/skills/openspec-epic-management/`; the skill now lives only
   in `.agents/skills/`.
4. Install the new skills and the updated schema as described in
   [Install](#install). Existing epics need no migration: artifacts and Story
   Index checkboxes are unchanged.

## Validation and maintenance

After changing the schema, run `openspec schema validate epic-driven` and
`openspec schema which epic-driven`. For lifecycle checks, use a disposable
initialized project, not a real project's changes:

- A new epic has vision ready and roadmap/stories blocked; each completed
  artifact unlocks the next.
- PROPOSE runs the create lifecycle checkpoints and generates all three
  artifacts; incremental CONTINUE generates one.
- The epic has no apply phase and epic workflows never edit product code.
- NEXT plans a normal `spec-driven` child and stops before implementation. With
  a linked preset, the child records that preset and the epic records none.
- Invalid story graphs stop selection; later stages cannot bypass blockers.
- STATUS and NEXT use checkbox state for completion and stage gates without
  querying every child's status or tasks.
- ARCHIVE STORY checks a box only after its child archive succeeds.
- ARCHIVE EPIC offers to archive active stories with all tracked tasks complete.
- SYNC adds missing unchecked index entries and never changes existing boxes.
- REPLAN cannot rename, move, or delete active or archived stories.

Schema validation checks the artifact graph and templates, not the agent's
cross-change behavior. Exercise the skill scenarios separately with your
assistant. Keep mode rules in `openspec-epic-management` and its references;
the entry-point skills only select a mode and describe its input.

## Boundaries

There is no epic-wide apply, cross-change graph in OpenSpec core, hand-maintained
progress queue, or Jira/GitLab synchronization. The skills orchestrate existing
workflows; they do not replace them or enforce behavior through executable hooks.
New learning changes future work or adds replacement stories, never silently
rewrites delivery history.

Archive stories through `/openspec-epic-archive-story`, then archive the epic
through `/openspec-epic-archive` only after every included story is checked (or
explicitly removed while still planned) and the initiative success measures
have been reviewed.

## References

- [OpenSpec custom schemas](https://openspec.dev/docs/customize-schemas)
- [OpenSpec skills](https://openspec.dev/docs/skills)
- [OpenSpec workflow profiles](https://openspec.dev/docs/profiles)
- [Lifecycle actions](https://openspec.dev/docs/lifecycle-actions)
- [Presets](https://openspec.dev/docs/presets)
- [Stores](https://openspec.dev/docs/stores)
- [Supported tools and skill invocation](https://openspec.dev/docs/supported-tools)
- [Upgrade to OpenSpec 2.0](https://openspec.dev/docs/upgrade-to-2)
- [AIDE Spec Kit extension](https://github.com/mnriem/spec-kit-extensions/tree/main/aide), a design reference

## License

[MIT](LICENSE).
