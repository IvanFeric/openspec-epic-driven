# ARCHIVE EPIC mode

Archive the epic through the installed `openspec-archive-change` skill. Before
doing so, offer to archive any active stories whose tracked tasks are all
complete:

1. Select the epic and parse its stories. Use checkboxes to identify unfinished
   stories and active-change inventories to identify unchecked active children.
2. For those active children only, read the entry whose `name` exactly matches
   the child in `openspec list --json` for the child's own root (with its
   `--store`). An active story is eligible for the offer only when
   `totalTasks` is greater than zero and `completedTasks` equals `totalTasks`.
   A child with no tracked tasks is not considered finished by this check.
3. If eligible stories exist, ask whether to archive them as part of this epic
   archival. On approval, run ARCHIVE STORY for each accepted candidate so the
   normal child archive workflow runs and the corresponding boxes are checked.
   If declined, stop without archiving the epic.
4. Before archiving the epic, require every remaining listed story to be
   checked. An unchecked active story with incomplete tasks must be completed
   and archived separately. An unchecked planned story must first be explicitly
   removed through REPLAN; do not silently drop it.
5. Once all included stories are checked and the initiative success measures
   have been reviewed, invoke `openspec-archive-change` for the epic itself
   using the epic's selected store. The epic has no tasks or delta specs, so
   that workflow reports no task warning and skips spec sync; do not run
   `openspec-sync-specs` against the epic. Let project archive lifecycle
   actions run as they would for any change.
