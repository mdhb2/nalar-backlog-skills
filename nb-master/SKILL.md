---
name: nb-master
description: Single entry point for Backlog.md work. Use to create, read, search, update, or split tasks and subtasks, add comments and handoff notes, manage docs, and propose or update project decisions, all through the Backlog CLI.
---

# nb-master

Entry point for Backlog operations. Use the `backlog` CLI only. Never edit Backlog-managed Markdown files directly.

## Startup (every operation)

1. `backlog --version`. If missing, stop and report that Backlog CLI is required. Do not edit files as fallback.
2. `backlog agent-instructions`. If output contains "Initialization Required", stop and tell the user to run `backlog init`.
3. Read only the guide the step needs: `backlog agent-instructions task-creation|task-execution|task-finalization|records`.

## Intent routing

| Intent | Load reference | Load template |
|---|---|---|
| Create task, duplicate check | `references/backlog-write.md`, `references/writing-standards.md` | `templates/task-small.md` or `templates/task-medium.md` or `templates/task-large.md` |
| Read task, search, list | `references/backlog-read.md` | none |
| Update task fields | `references/backlog-write.md` | none |
| Subtask | `references/backlog-write.md` | `templates/subtask.md` |
| Comment, progress, test, handoff | `references/task-lifecycle.md` | `templates/implementation-comment.md`, `templates/testing-comment.md`, `templates/handoff-comment.md` |
| Docs (PRD, SRS, guide) | `references/artifact-mapping.md`, `references/backlog-write.md` | `templates/prd.md`, `templates/srs.md` |
| Decision | `references/artifact-mapping.md`, `references/backlog-write.md` | `templates/decision.md` |

Load references only when the operation needs them.

## Core rules

1. Search before create (`backlog search "<topic>" --plain`). If a candidate exists, read it and ask the user: update it or create new.
2. Choose template by size: small (one outcome), medium (scope and AC), large (split into subtasks, link PRD/SRS docs).
3. Every write is followed by a read-back (`task view --json`, `doc view`, `decision view`). Compare with intent. Report the ID.
4. Never claim a write succeeded without CLI evidence.
5. After a failed write, read the record before any retry. Never retry blindly.
6. Decisions are created as `proposed`. Accept, reject, or supersede only after explicit user approval.
7. Check acceptance criteria only with evidence. Move to `Done` only when all AC are checked. Never use `--force` unless the user asks.
8. Keep task-specific choices in Q&A (`task ask`/`task answer`), not in Decisions.
9. Do not invent IDs, flags, or CLI results. Unknown flag: check `backlog <command> --help`.

## Errors

- Unknown flag or command: run `--help`.
- Task not found: search once, then ask the user.
- Assignee owned by someone else: stop and ask. Use `--take-over` only with user confirmation.
- Decision conflict or superseding an accepted decision: stop and ask.
