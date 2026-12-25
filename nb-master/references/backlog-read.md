# Read and search

Use `--plain` for human output, `--json` for structured output. Do not combine them.

## Startup check
- `backlog --version`
- `backlog agent-instructions`

## Search
- `backlog search "query" --plain`
- `backlog search "query" --type task,document,decision --plain`
- `backlog search "query" -a @name -l label --plain`
- Paging: `--max-count N --skip N`. `--count` for total only.

## List tasks
- `backlog task list --plain`
- `backlog task list --search "query" --plain`
- `backlog task list --status "To Do" --plain`
- `backlog task list --parent TASK-1 --plain` (subtasks)
- `backlog task list --needs-feedback --plain` (open questions)
- `backlog task list --completed --search "query" --plain` (finished history)
- `backlog task list --ready --plain` (unblocked)

## View task
- `backlog task view TASK-1 --plain` or `backlog task TASK-1 --plain`
- `backlog task view TASK-1 --json` for structured checks.
- Output contains: description, AC, DoD, plan, notes, comments, Q&A, subtasks, dependency graph, docs, decisions, final summary, workflow history.
- Read `Decision warning` lines. A superseded decision needs attention.

## View docs and decisions
- `backlog doc list --plain`, `backlog doc search "query" --plain`
- `backlog doc view doc-1 --plain`, `backlog doc view ./guides/file.md --plain`
- `backlog decision list --plain`, `backlog decision list -s accepted --plain`
- `backlog decision search "query" --plain`
- `backlog decision view decision-1 --plain`

## Read-only requests
Do not run any write command when the user only asks to read.
