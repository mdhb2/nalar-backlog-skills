# Create and update

## Create task
```bash
backlog task create 'Title' \
  -d $'Why the task exists.\nNon-obvious context.' \
  --ac 'Testable outcome one' \
  --ac 'Testable outcome two' \
  --priority high --type task -l label1,label2 --plain
```
- Use single quotes or `$'...'` for backticks and newlines. A literal `\n` stays as text.
- Do not add `--plan` to future `To Do` tasks. Record plan when activating (`-s "In Progress"`).
- Link docs and decisions with `--doc doc-1` and `--decision decision-1` only when they govern the task.
- Dependencies: `--dep TASK-1` only for real ordering needs.
- `-a` sets assignee. Omitting it uses `defaultAssignee` if configured. `-a ""` leaves unassigned.

## Create subtask
```bash
backlog task create -p TASK-1 'Subtask title' -d '...' --ac '...' --plain
```
- `-p` is parent. `--dep` is dependency. Do not mix them.
- Subtask IDs look like `TASK-1.1`.

## Edit task
```bash
backlog task edit TASK-1 -t 'New title' -d $'New description' --priority medium --plain
backlog task edit TASK-1 -s 'In Progress' -a @name --plain
backlog task edit TASK-1 --add-label x --add-doc doc-1 --add-decision decision-1 --plain
backlog task edit TASK-1 --add-dep TASK-2 --plain
backlog task edit TASK-1 --ac 'New criterion' --plain
```
- Plain list flags (`--label`, `--dep`, `--ref`, `--doc`, `--decision`, `--modified-file`) REPLACE the whole list. Use `--add-*` or `--remove-*` for one item.
- Do not mix replace, clear, and incremental flags on the same list.
- Assignee owned by another: CLI refuses. Show holder and ask. Only then repeat with `--take-over <revision>`.

## Notes, plan, comments
- `--plan $'1. step\n2. step'` (replace) or `--append-plan 'step'`
- `--append-notes 'progress'`
- `--comment 'text' --comment-author @name` (append-only)
- `--add-modified-file path` for each changed file

## Acceptance criteria and DoD
- `--check-ac 1`, `--uncheck-ac 1`, `--check-dod 1` only with evidence.
- `--final-summary 'text'` only during finalization.
- Status `Done` is refused if AC is open. Do not use `--force` unless the user asks.

## Q&A
- `backlog task ask TASK-1 'question' --author @name`
- `backlog task answer TASK-1 1 'answer' --author @name`
- `backlog task promote-answer TASK-1 1 --title 'rule'` only when the answer sets a project-wide rule.

## Docs
- `backlog doc create 'Title' -p guides -l guide -c $'# Body'`
- `backlog doc edit doc-1 --title 'New' --add-label x`
- `backlog doc edit doc-1 --content '...'` REPLACES body. Read current body first and prepare full text.
- `backlog doc edit doc-1 --clear-content` erases body (needs confirmation).
- Link to task: `backlog task edit TASK-1 --add-doc doc-1`

## Decisions
- Create (proposed): `backlog decision create 'Title' --context '...' --decision '...' --consequences '...' --alternatives '...'`
- Do not add `-s accepted` on create.
- Accept: `backlog decision accept decision-1` (only after user approval)
- Reject: `backlog decision reject decision-1` (only after user approval)
- Supersede existing: `backlog decision supersede decision-1 --with decision-2`
- Supersede with new record: create `proposed` first, then `supersede --with`. Do NOT use `supersede "title"`: it creates an accepted decision.
- Edit: `backlog decision edit decision-1 -t 'Title' --context '...'`

## Verify every write
- Task: `backlog task view TASK-1 --json`
- Doc: `backlog doc view doc-1 --plain`
- Decision: `backlog decision view decision-1 --plain`
- Compare fields with intent. If mismatch, report and fix with another edit. Do not repeat the whole create.
