# NEXT mode

Determine done, dependencies, and stage gates from Story Index checkboxes; use
the active-change inventory only to avoid recommending an existing child again.

If the user specifies a story ID, require it to exist and be available before
planning it. Otherwise explain its blockers or existing child state. Never
substitute a different story silently.

## Recommend

If the user asks only what to work on, recommend the first available story and
show other parallel-safe candidates. Do not write files. Include this
ready-to-run handoff (include `--store` when the story or epic uses one, and
`--preset` only when the user named a preset):

```text
/openspec-propose <child-change-name> [--store <story-store-id>] [--preset <preset-name>] from epic <epic-name>, story <story-id>:
<story title, outcome, acceptance signals, likely capabilities, store, and constraints>
```

Use `$openspec-propose` in Codex, or the user's assistant's skill invocation
form.

## Start

If the user explicitly asks to start a story, announce the selected story and
invoke the installed `openspec-propose` skill with that handoff, using the
story's store as the propose workflow's sticky store. Do not recreate or
abbreviate its planning workflow; it runs its own project check and create
lifecycle actions.

Before invoking it, decide how the child selects its workflow. Run
`openspec instructions create --json` in the child's root (add the story's
`--store` when set, and `--preset <name>` when the user named a preset). The
`preset` field names the linked preset (OpenSpec 2.4+) that the new change will
use:

- **No `preset` field**: require `--schema spec-driven` when the child is
  created.
- **`preset` present**: do not pass `--schema`; naming a schema opts the change
  out of presets and drops the team's preset rules and lifecycle actions. Let
  the child use the default preset, or require `--preset <name>` when the user
  named one. If the command fails because the named preset is not linked, stop
  and report the linked presets from its error.

After creation, confirm with `openspec status --change <child-change-name>
--json` (with the story's `--store` when set) that `schemaName` is
`spec-driven`. If it is not, stop before writing artifacts and report the
mismatch and the `preset` it used. Suggest a rerun with `--preset <name>` for
a preset whose schema is `spec-driven`, or with `--schema spec-driven` to use
no preset. Do not delete the created change.

Require the child proposal to begin with:

```markdown
> Parent epic: `<epic-name>`  
> Roadmap story: `<story-id>`  
> OpenSpec store: `<story-store-id-or-epic-root>`
```

The proposal workflow is planning-only. Never carry an implementation request
through it. After proposal, specs, design, and tasks are ready, stop and wait for
a separate `/openspec-apply-change <child-change-name>` (with the story
`--store` when set).
