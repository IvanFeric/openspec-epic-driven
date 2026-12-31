# PROPOSE mode

Create the epic (if needed) and generate `vision.md`, `roadmap.md`, and
`stories.md` in one planning pass. This workflow authorizes planning only.
Do not edit product code. Do not start a child story or apply anything, even if
the request or a lifecycle action asks for it.

1. **Understand the request.** If there is no input, ask what initiative to
   plan. Derive a kebab-case epic name. Ask about ambiguity that would
   materially change scope or success criteria; record smaller assumptions in
   the artifacts.
2. **Select the store** for the epic as in Store selection.
3. **Load project context.** Run:

   ```bash
   openspec instructions create --json
   ```

   If the response has a `preset` field (OpenSpec 2.4+ with linked presets),
   run it again as `openspec instructions create --schema epic-driven --json`
   and use only that second response, ignoring any `lifecycleError` from the
   first. The epic never uses a preset, so it must not run a preset's context
   or lifecycle actions. Do not pass `--schema` otherwise; OpenSpec 2.3 rejects
   it for `create`.

   Use the returned `root.path` as the authoritative OpenSpec root. If it
   reports `no_openspec_root` or a null root, stop without writing and follow
   the Project check. For any other root failure, stop and report the error;
   do not fall back to the current directory.

   The response may include `context` (project background), `lifecycle`
   (`before`, `completed`, `handling`), or `lifecycleError`. Apply `context` as
   a constraint on planning decisions; do not copy it into artifacts.
4. **Check for an existing change.** If `openspec list --json` already lists a
   change with that name, ask whether to fill its missing artifacts or pick a
   new name. When filling an existing epic, confirm its `schemaName` is
   `epic-driven`, skip creation and its lifecycle checkpoints, and continue at
   step 6.
5. **Create the epic.**
   - If `lifecycleError` is present, report its `issues` and `fix` and stop
     before creating any files.
   - If `lifecycle.before` is present, handle those actions once, following
     `lifecycle.handling`.
   - Always use `--schema epic-driven`:

     ```bash
     openspec new change "<epic-name>" --schema epic-driven
     ```

   - If `openspec new change` fails, report the error and stop. Otherwise,
     handle `lifecycle.completed` once from the step 3 response, following
     `lifecycle.handling`, before writing any planning artifact. If an action
     fails, keep the change and report what happened. If the user asks to
     retry, check what the action already did.
6. **Write the artifacts** in schema order (`vision`, then `roadmap`, then
   `stories`). For each missing artifact, run
   `openspec instructions <id> --change "<epic-name>" --json`, treat its
   `context` and `rules` as constraints, read dependency files from disk, and
   write `resolvedOutputPath`. Re-run
   `openspec status --change "<epic-name>" --json` after each write.
7. **Assign stores.** When writing `stories.md`, if the initiative spans
   multiple OpenSpec roots, run `openspec store list --json` and set **Store**
   on each story that is not in the epic's root. Ask which stories belong to
   which store when that would change delivery ownership. Omit **Store** when
   every child shares the epic root.
8. **Build the Story Index** with an unchecked box per new story ID. Preserve
   existing checkbox states when filling an existing epic. Do not inspect child
   archives or infer checked states during propose.
9. Show `openspec status --change "<epic-name>"` and stop. The CLI may report
   the epic as ready to apply; ignore that, because the epic is never applied.

Prompt: artifacts are ready for review. Next:
`/openspec-epic-status <epic-name>`, then `/openspec-epic-next <epic-name>`.
For incremental planning instead, use `/openspec-new-change <epic-name>` with
the `epic-driven` schema followed by `/openspec-continue-change <epic-name>`,
when those optional workflows are installed.
