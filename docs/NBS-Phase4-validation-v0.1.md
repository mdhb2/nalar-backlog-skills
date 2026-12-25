# NBS Phase 4 Validation (v0.1)

Date: 2026-12-25. Scratch projects under `/tmp/opencode/nbs-phase4-*`.

## Environment

- Backlog.md CLI: 2.0.6
- Skills CLI: npx skills 1.12.2
- OpenCode: 2.6.7
- OMP: 19.8.8
- Hermes: not installed (`hermes: command not found`); `~/.hermes` exists

## 14.1 Skill packaging

- [x] Both skill directories exist: `nb-master`, `nb-taste-learning`.
- [x] Directory name matches frontmatter `name`.
- [x] `SKILL.md` frontmatter parses.
- [x] All referenced files exist. nb-master routes 10 files; nb-taste-learning routes 5.
- [x] References are loaded only when needed. SKILL.md routing table loads only the references and templates for the current operation; OpenCode and OMP runs read only the references matching the task.
- [x] No stale reference to removed skills. `TASTE-001` and `archived/` appear only as explicit "do not" notes in `nb-taste-learning/references/taste-format.md`.

Fix found: nb-master routing table now names every template path explicitly (`templates/testing-comment.md`, `templates/handoff-comment.md`, `templates/task-small.md`, `templates/task-medium.md`, `templates/task-large.md`). Before the fix these 5 templates were not literally named in SKILL.md.

Token review: nb-master SKILL.md 2864 bytes, nb-taste-learning SKILL.md 3302 bytes. Largest reference `backlog-write.md` 541 words.

## 14.2 Backlog CLI capability

Verified in scratch project:

- [x] Detect CLI version (`backlog --version` -> 2.0.6).
- [x] Read agent instructions (`backlog agent-instructions`, plus task-creation/task-execution/task-finalization).
- [x] Read command help.
- [x] Create task.
- [x] Read task.
- [x] Search task.
- [x] Update task.
- [x] Create subtask.
- [x] Add comment.
- [x] Update notes/final summary.
- [x] Create/read/update doc.
- [x] Create/read/accept/reject decision.
- [x] Verify all writes.
- [x] Direct file editing is not used by the skill. CLI edits Backlog-managed files only.

## 14.3 Functional workflows (nb-master, OpenCode run --auto)

- [x] Create small task from conversation. OpenCode run created TASK-1 with one AC and read it back. Note: `--type documentation` was rejected; the agent recovered with `--type docs`.
- [x] Create medium task with AC and scope.
- [x] Create large task linked to PRD/SRS Docs. TASK-4 linked to doc-3 (PRD) and doc-4 (SRS) via `--add-doc`; read-back confirmed `documentation: ["doc-3","doc-4"]`.
- [x] Detect existing task and avoid duplicate. Second run searched, found TASK-1, reported it, and made no write.
- [x] Read task with subtasks and dependencies. TASK-1 read back with TASK-1.1 and TASK-1.2; TASK-1.2 depends on TASK-1.1.
- [x] Create multiple subtasks under one parent (TASK-1.1, TASK-1.2).
- [x] Add implementation progress comment (implementation note via `--append-notes`).
- [x] Add test evidence comment (comment with command, result, exit code).
- [x] Add handoff comment.
- [x] Update task without overwriting unrelated fields. TASK-1 priority low -> high while labels remained `other-actor`; JSON diff confirmed other fields unchanged.
- [x] Search and read a related Decision. Proposed decision-1; accepted decision-2 after explicit approval; search/list worked.
- [x] Verify write result (every write read back via `--json`/plain).
- [x] Docs: created runbook doc-2 and linked to TASK-1; created PRD doc-3 and SRS doc-4.
- [x] Open question: `backlog task ask TASK-1 ...` created Q1, unanswered, needsFeedback true.
- [x] Decision accepted only after approval; decision-1 left proposed.

## 14.4 Taste Learning (nb-taste-learning, OpenCode run --auto)

- [x] Detect explicit correction. Commit prefix preference -> proposal.
- [x] Detect repeated preference. "second time this sprint: use pnpm" -> `doc-5` active Taste.
- [x] Ignore one-time requirement. "blue export button for this release" rejected, no write.
- [x] Ignore project-specific bug as global Taste. Broken login button rejected, no write.
- [x] Search existing Taste before proposal. Both runs checked `backlog doc list --labels taste`.
- [x] Detect conflict with Decision. Tabs request vs accepted decision-2 (4 spaces) blocked; no write.
- [x] Ask approval. Proposal drafted, question asked; active write only after approval statement.
- [x] Do not activate when rejected. Rejected signals made no docs.
- [x] Save after approval. `doc-1` saved at `knowledge/taste/active`.
- [x] Read back saved Taste. `backlog doc view doc-1 --json` confirmed id/path/labels/content.
- [x] Preserve history during update. Exceptions updated; History kept Proposed + Activated + Updated lines.

## 14.5 Error and recovery

| Case | Command/result | Exit | Behavior |
|---|---|---:|---|
| CLI missing | PATH without backlog | 127 | `backlog: command not found`; skill stops and reports prerequisite |
| Wrong working directory | `backlog task list --plain` outside project | 1 | "No Backlog.md project found. Run `backlog init`..." |
| Unknown command | `backlog frobnicate` | 1 | `error: unknown command` + run --help hint |
| Unknown flag | `backlog task list --nonsense-flag` | 1 | `error: unknown option` + run --help hint |
| Task not found | `backlog task view TASK-999` | 1 | "Task TASK-999 not found..." |
| Duplicate task | second `task create 'Duplicate test'` | 0 | CLI allows duplicate titles; skill-level duplicate check is the guard (tested in 14.3) |
| Permission denied | chmod 500 backlog/tasks then edit | 1 | `EACCES ... No changes were applied` |
| Concurrent update | label added between read and update; priority update reapplied | 0 | other field preserved; skill rule: re-read latest then reapply only requested change |
| Partial save / failed Git commit | `auto_commit: false` in config; create exit 0, file present, git status untracked | 0 | No history rewrite; document that with auto_commit enabled a git hook failure can still leave a saved file. Backlog docs note this; skill rule: inspect record and `git status` before retry |
| Invalid status | `task edit TASK-1 -s "Not A Status"` | 1 | lists valid statuses; "No changes were applied" |
| Decision conflict | Taste vs accepted decision-2 | n/a | agent blocked write and asked user |
| Taste conflict | Tabs vs 4-space Decision | n/a | same, no write |

## 14.6 Installation and runtime

Skills CLI 1.12.2, local source and GitHub source `mdhb2/nalar-backlog-skills`:

- [x] Install all skills (`skills add <source> --all -p`): both dirs copied with references/ and templates/.
- [x] Install one skill (`-s nb-master`, `-s nb-taste-learning`, `-s '*' `): only requested skill installed.
- [x] Update skills (`skills update -p`): local path source -> "No project skills to update"; GitHub source -> "All project skills are up to date".
- [x] Remove skills (`skills remove nb-taste-learning -p`): removed from `.agents/skills`.
- [x] List (`skills list -p`): shows installed skill and source.
- [x] GitHub source install verified for all and one skill.

Runtime matrix (SRS §13.3):

| Runtime | Install | Discover skill | Load references | Execute CLI workflow | Status |
|---|---:|---:|---:|---:|---|
| OpenCode 2.6.7 | Yes | Yes (`opencode run` listed nb-master, nb-taste-learning) | Yes (run read nb-master/nb-taste-learning references) | Yes (created TASK-1, read-back verified) | Supported (tested 2026-12-25) |
| OMP 19.8.8 | Yes (`skills add --all` targets `.agents/skills`) | Yes (`omp render-system` lists both skills) | Not tested | Not tested | Partially tested: install + discovery only |
| Hermes | Not tested | Not tested | Not tested | Not tested | Not tested (binary not installed) |

OMP limitation: `omp -p` failed with `404 [429] FreeUsageLimitError` (free usage limit) because no configured provider credential with remaining quota was available in this environment. Install and discovery were verified via `omp render-system`; reference loading and CLI workflow were not run. OMP is not marked supported.

## Gaps and notes

- OMP execution test pending credentials.
- Hermes not available; cannot claim support.
- Concurrent update and failed git commit are documented behavior, not automated tests.
- SRS §9.9 previously showed a YAML frontmatter Taste format; see updated section matching implementation (`## Metadata` section, `doc-N` ID, Backlog doc archive).
