# SYNC mode

Maintain missing Story Index entries. Do not implement, apply, run spec-sync
(`openspec-sync-specs`), or derive completion from child archive state. This
mode is unrelated to the delta-spec sync workflow and must never merge specs
for the epic.

1. Select the epic and parse stories.
2. Do not query child state or change any existing checkbox.
3. Run the Project check. If the index is missing entries, append an unchecked
   line per missing story ID without changing titles, Change names, Store, or
   other body fields.
4. Summarize the entries added. Existing checkbox states remain authoritative.

Do not invent a second progress model (no in-progress checkboxes).
