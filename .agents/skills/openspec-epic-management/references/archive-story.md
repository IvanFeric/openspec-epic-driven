# ARCHIVE STORY mode

Archive one child story and record its completion on the parent epic.

1. Select the epic, parse its stories, and require the supplied story ID to
   identify exactly one story. Resolve its **Store** (or the epic root).
2. Invoke the installed `openspec-archive-change` skill for that story's child
   change, using its store. That workflow runs its own checks, delta-spec sync,
   and any project archive lifecycle actions; let them run normally. Do not
   archive the epic in this mode.
3. Only after the child archive succeeds, set that story's Story Index box to
   `[x]`. If the index entry is missing, append it checked. Change no other
   story fields. If the archive fails, is cancelled, or stops on a
   `lifecycleError` or archive-target collision, leave the checkbox unchanged.
4. Report the archived child and updated epic index, then suggest
   `/openspec-epic-status <epic-name>`.
