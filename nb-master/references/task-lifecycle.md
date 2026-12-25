# Task lifecycle

Follow the order below. Each step has a CLI action and a verification.

1. Read: `backlog task view TASK-1 --json`. Check status, AC, Q&A, dependencies.
2. Unanswered question blocks work. Answer or ask the user first.
3. Claim: `backlog task edit TASK-1 -s 'In Progress' -a @name --plain`
4. Plan: `backlog task edit TASK-1 --plan $'1. ...\n2. ...' --plain`. Ask for approval if the plan has a product, architecture, or workflow decision.
5. Implement in short loops. After each loop:
   - `--append-notes 'what changed'`
   - `--add-modified-file path`
   - `--comment 'progress or test evidence' --comment-author @name`
6. Ask unclear questions: `backlog task ask TASK-1 '...' --author @name`.
7. Finalize only with evidence (see below).

## Comment types
- Implementation: `--append-notes` for progress. Use comment for discussion.
- Testing: `--comment` with command, result, and exit code.
- Handoff: `--comment` using `templates/handoff-comment.md`.

## Finalization
1. Read task. Map each AC and DoD item to objective evidence (test output, command result). Code presence is not evidence.
2. Run tests/linters for the change.
3. `backlog task edit TASK-1 --check-ac 1,2 --check-dod 1 --plain` only for proven items.
4. `backlog task edit TASK-1 --final-summary 'what changed, verification, risks' --plain`
5. `backlog task edit TASK-1 -s Done --plain`. If refused, read the open AC and fix. Do not force.
6. Verify: `backlog task view TASK-1 --json`.

## Rules
- Do not create follow-up tasks without user approval.
- Subtasks: finalize each separately. Parent finishes only after all subtasks are Done.
- Do not run `archive`, `delete`, or `cleanup` unless user asks. Read `backlog agent-instructions records` first.
