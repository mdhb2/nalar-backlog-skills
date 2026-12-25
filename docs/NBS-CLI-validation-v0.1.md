# NBS CLI Validation v0.1 (Phase 0)

| Field | Value |
|---|---|
| Backlog CLI | `2.0.6` (`backlog --version`) |
| Validation date | 2026-12-25 |
| Test project | `/tmp/opencode/nbs-phase0` (scratch, `backlog init --defaults --no-git --no-agent-instructions`) |
| Scope | Task, subtask, dependency, comments, Q&A, docs, decisions |

## Validated commands

### Startup
- `backlog --version` returns `2.0.6`.
- `backlog agent-instructions` prints overview. Guides: `overview`, `task-creation`, `task-execution`, `task-finalization`, `records`, `init-required`. Use `--list` to see them.
- Outside an initialized project it exits 0 and prints the `init-required` notice. NBS must detect this and stop.

### Tasks
- `backlog task create "Title" -d "..." --ac "..." --priority high --type task -l a,b -s "To Do" --plain`
- `backlog task create -p TASK-1 "Subtask"` creates subtask `TASK-1.1`.
- `backlog task create "X" --dep TASK-1` and `backlog task edit TASK-2 --add-dep TASK-1` both work.
- `backlog task create ... --doc doc-1 --decision decision-4` stores links.
- `backlog task view TASK-1 [--plain|--json]` shows subtasks, docs, decisions, dependency graph, Q&A, comments.
- `backlog task list [--plain|--json]`, `--search`, `--status`, `--parent`, `--needs-feedback`, `--completed`, `--count` work.
- `backlog task TASK-1 --plain` alias works.
- `backlog task edit`: `-t`, `-d`, `-s`, `--priority`, `--ac`, `--check-ac`, `--uncheck-ac`, `--dod`, `--check-dod`, `--plan`, `--append-plan`, `--notes`, `--append-notes`, `--final-summary`, `--comment` + `--comment-author`, `--add-label`, `--add-doc`, `--add-decision`, `--add-dep`, `--add-modified-file`, `-a`.
- `backlog task ask TASK-2 "question" --author @x` and `backlog task answer TASK-2 1 "answer" --author @y` work.

### Docs
- `backlog doc create "Title" -p guides -l a,b -c "body"` writes `backlog/docs/guides/<Title>.md` and returns `doc-N`.
- `backlog doc list`, `doc search`, `doc view doc-N [--plain|--json]`, `doc view ./path.md` work.
- `backlog doc edit doc-N --title --content --add-label` works. `--content` replaces the whole body.
- Nested path works: `doc create "T" -p knowledge/taste/proposed -l taste,proposed` writes `backlog/docs/knowledge/taste/proposed/T.md`.
- `doc edit doc-N -p <path> --add-label --remove-label` moves the file and swaps labels.
- `doc list --labels a,b --search "q" --json` works; `doc view doc-N --json` includes `id`, `path`, `labels`, `archived`, `content`, `referencedBy`.
- `doc archive doc-N` moves the file to `backlog/archive/docs`, keeps the ID, hides it from active list/search; `doc list --archived` and `doc restore doc-N` work. `archive`/`restore` accept no `--plain`.
- CLI owns the YAML frontmatter of a doc; body content is stored after it and returned verbatim in `--json`.

### Decisions
- `backlog decision create "Title" --context --decision --consequences --alternatives` creates `proposed` by default.
- `backlog config get decisionStatuses` returns `proposed, accepted, rejected, superseded`.
- `backlog decision list|search|view` work. `-s` filters status.
- `accept` and `reject` work.
- `backlog decision edit dec-N -t ... --context ...` works.
- `backlog decision supersede A --with B` marks A superseded and sets `Superseded by`.
- `backlog decision supersede A "New title" --decision "..."` creates the replacement as **accepted** by default. Use `-s proposed` to keep NBS rule.

## Verified behavior and exit codes

| Case | Result |
|---|---|
| `task edit TASK -s Done` with open AC | refused, exit 1, AC stays open |
| `--force` with open AC | allowed, AC stays unchecked |
| `--plain` with `--json` | rejected, exit 1 |
| Unknown flag | rejected, exit 1 |
| Task not found | exit 1 |
| Assignee change on task owned by another | needs `--take-over <revision>` |
| `--plan` while `To Do` | accepted (CLI does not block it) |
| `--final-summary` while `To Do` | accepted (CLI does not block it) |
| Literal `\n` in `-d` | stored as literal text. Use `$'...'` for real newlines |
| Supersede a rejected decision | refused, exit 1 |

## Limitations for NBS rules

1. `decision supersede ... "title"` creates an **accepted** decision. NBS must use `decision create` (proposed) then `supersede --with`, or pass `-s proposed`.
2. CLI accepts `--plan` and `--final-summary` before active or terminal status. NBS must enforce the workflow itself.
3. Assignee takeover needs revision token. Do not use `--take-over` without user confirmation.
4. `task view` warns about superseded decision references. NBS must check the warning.
5. Shell quoting: use single quotes or `$'...'` for backticks and newlines.
6. `--content` on `doc edit` replaces the full body. Read the doc first.
7. Subtask IDs are dotted (`TASK-1.1`).

## Open items carried forward
- Pin minimum supported CLI version (`2.0.6` tested).
- Confirm Skills CLI install syntax (Phase 1/4).
