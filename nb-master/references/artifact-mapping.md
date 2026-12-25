# Artifact mapping

| Information | Backlog location | Command |
|---|---|---|
| Task | Task | `backlog task create` |
| Subtask | Task with parent | `backlog task create -p TASK-1` |
| Dependency | Task dependency (not parent) | `--dep` / `--add-dep` |
| PRD, SRS, technical doc, reusable guide | Doc | `backlog doc create -p <folder>` |
| Official project decision | Decision | `backlog decision create` (proposed) |
| Task-specific question and answer | Task Q&A | `backlog task ask` / `answer` |
| Discussion, progress, testing evidence | Task comment or notes | `--comment` / `--append-notes` |
| Handoff | Task comment | `--comment` with handoff template |
| Final result | Task final summary | `--final-summary` |
| Taste | Doc under `knowledge/taste/proposed` or `knowledge/taste/active` | `nb-taste-learning` via `backlog doc create/edit` |

## Choosing
- Reusable for many tasks: Doc.
- Governs future work across the project: Decision (proposed until approved).
- Only this task: Q&A or comment.
- Team keeps records elsewhere: link the URL or path with `--add-doc`. Do not duplicate.

## Search before creating a record
`backlog search 'topic' --type document,decision --plain`
