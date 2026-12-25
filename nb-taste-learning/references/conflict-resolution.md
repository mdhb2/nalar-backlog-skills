# Conflict resolution

## Priority

1. Accepted official Decision.
2. Active Taste.
3. Task requirement (Taste never changes a task requirement automatically).

## Checks before any proposal or change

```bash
backlog doc list --labels taste --plain
backlog doc list --search "<topic>" --plain
backlog decision list -s accepted --plain
backlog decision list -s proposed --plain
backlog decision view decision-N --plain
```

Search synonyms, not only the exact words. Read candidate records before concluding there is no conflict.

## When a conflict exists

- Decision vs new Taste: report the Decision ID and the conflict. Do not create or activate the Taste unless the user decides. If the user overrides, record the exception and history; never edit or supersede the Decision silently.
- Taste vs Decision (Decision changed later): report both IDs and ask which applies. Do not change either silently.
- Taste vs Taste: show both IDs and the difference, then ask which rule applies.
- Taste vs task requirement: keep the task requirement; note the Taste in the proposal's conflict check.

## Changing an active Taste

- Update only after explicit user approval.
- Keep the full previous content in `History`; never remove earlier entries.
- Never delete an active Taste. Archive it with `backlog doc archive doc-N` after approval.
- If a change affects scope or meaning, propose a new Taste or an update with the old rule quoted in History.
