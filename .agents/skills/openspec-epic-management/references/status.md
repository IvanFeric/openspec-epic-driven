# STATUS mode

Read-only. Do not write files.

Select the epic and parse its stories, then show:

- epic store / OpenSpec root;
- current stage and its exit criteria;
- counts for done, active, available, and blocked stories (done comes from
  checked boxes; active is determined from the lightweight active-change list);
- each story's **Store** when set;
- each active child change by name, without querying its planning or task
  progress;
- available stories in selection order;
- blocked stories with unmet dependency IDs;
- unchecked stories with active children, which must be resumed rather than
  proposed again.

Treat checked boxes as done and unchecked boxes as unfinished. Do not check
archive state for drift. Query each child's active-change inventory in that
story's **Store** when set.

End with the next step: `/openspec-epic-next <epic-name>` when a story is
available, or the blockers to resolve otherwise.
