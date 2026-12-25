# Nalar Backlog Skills (NBS)
## Software Requirements Specification (SRS)

| Field | Value |
|---|---|
| Product | Nalar Backlog Skills |
| Short name | NBS |
| Document | SRS |
| Version | 0.1 |
| Status | Draft for review |
| Date | 25 December 2026 |
| Related document | NBS PRD 0.1 |

---

## 1. Purpose

Dokumen ini menjelaskan spesifikasi teknis yang harus diikuti coding agent saat mengimplementasikan NBS.

SRS ini menentukan struktur repository, kontrak skill, operasi Backlog CLI, template, aturan data, error handling, dan test cases.

SRS tidak mengizinkan coding agent mengasumsikan command yang belum divalidasi. Command examples di dokumen ini mengacu pada dokumentasi upstream Backlog.md yang diperiksa pada 25 December 2026. Versi CLI yang digunakan untuk rilis harus ditetapkan dan diuji.

## 2. Scope

NBS terdiri dari dua Agent Skills:

- `nb-master`
- `nb-taste-learning`

Tidak ada skill `nb-create`, `nb-read`, `nb-write`, `nb-standards`, atau skill workflow development lain pada rilis awal.

Read/write behavior adalah kapabilitas internal `nb-master`. Reference dan template bukan skill terpisah.

## 3. Terms

| Term | Meaning |
|---|---|
| Skill | Direktori Agent Skills dengan `SKILL.md` |
| Reference | Dokumen instruksi tambahan yang dibaca sesuai kebutuhan |
| Template | Format baku untuk konten yang dibuat |
| Backlog CLI | Command-line interface resmi Backlog.md |
| Task | Unit pekerjaan Backlog |
| Subtask | Task yang memiliki parent task |
| Dependency | Hubungan urutan kerja; bukan parent-child |
| Docs | Dokumen project yang dikelola Backlog |
| Decision | Keputusan resmi project |
| Taste | Preferensi/pola kerja user yang disetujui |
| Write verification | Membaca ulang hasil operasi tulis |

## 4. Architecture

### 4.1 High-level architecture

```text
User / Conversation Context
           |
           v
       nb-master
           |
     Intent classifier
           |
    +------+------+--------------------+
    |      |      |          |          |
 Create  Read   Update    Docs       Decisions
    |      |      |          |          |
    +------+------+----------+----------+
                   |
              Backlog CLI
                   |
               Backlog.md
                   |
                  Git

        Learning signal (optional)
                   |
                   v
           nb-taste-learning
                   |
          Proposal + approval
                   |
          Taste documentation
```

### 4.2 Component responsibilities

| Component | Responsibility |
|---|---|
| Agent runtime | Loads and executes Agent Skills |
| `nb-master` | Routes user intent to Backlog operations |
| References | Define operational rules and CLI workflows |
| Templates | Define consistent content structure |
| `nb-taste-learning` | Proposes and maintains approved Taste |
| Backlog CLI | Reads and mutates Backlog records |
| Backlog.md | Stores tasks, docs, decisions, metadata |
| Git | Stores project history and versioned records |

### 4.3 Architecture constraints

- No custom database.
- No local index or duplicated task store.
- No project mapping config.
- No Backlog MCP requirement.
- No shell script wrapper unless a validated need appears.
- No direct mutation of Backlog-managed Markdown files.
- Skills must remain portable across supported Agent Skills runtimes.

## 5. Repository Structure

```text
nalar-backlog-skills/
├── nb-master/
│   ├── SKILL.md
│   ├── references/
│   │   ├── backlog-read.md
│   │   ├── backlog-write.md
│   │   ├── task-lifecycle.md
│   │   ├── artifact-mapping.md
│   │   └── writing-standards.md
│   └── templates/
│       ├── task-small.md
│       ├── task-medium.md
│       ├── task-large.md
│       ├── subtask.md
│       ├── implementation-comment.md
│       ├── testing-comment.md
│       ├── handoff-comment.md
│       ├── prd.md
│       ├── srs.md
│       └── decision.md
│
├── nb-taste-learning/
│   ├── SKILL.md
│   ├── references/
│   │   ├── learning-rules.md
│   │   ├── taste-format.md
│   │   └── conflict-resolution.md
│   └── templates/
│       ├── taste-proposal.md
│       └── taste-record.md
│
├── README.md
├── LICENSE
└── AGENTS.md
```

### 5.1 File responsibilities

- `SKILL.md`: entry instructions, trigger conditions, workflow, and reference loading.
- `references/backlog-read.md`: read/search/list workflows.
- `references/backlog-write.md`: create/update workflows.
- `references/task-lifecycle.md`: status, comments, implementation, testing, handoff.
- `references/artifact-mapping.md`: correct storage location for each artifact.
- `references/writing-standards.md`: quality and language rules.
- `templates/`: reusable content structures.
- Taste references: learning signals, approval, format, conflict handling.

Do not copy all reference contents into `SKILL.md`. Load only the relevant reference for the requested operation.

## 6. Agent Skill Requirements

### SRS-SK-001: Skill format
Each skill MUST have a `SKILL.md` file with valid Agent Skills frontmatter.

Minimum example:

```yaml
---
name: nb-master
description: Read and manage project tasks, subtasks, comments, docs, and decisions in Backlog.md using the Backlog CLI.
---
```

The description MUST state when the skill should be used. Keep the skill name aligned with its directory name.

### SRS-SK-002: `nb-master`
`nb-master` MUST:
- Be the single entry point for Backlog operations.
- Classify intent as create, read, search, update, subtask, comment, docs, decisions, or handoff.
- Load only relevant references.
- Use templates for consistent writes.
- Search before creating.
- Use CLI only for Backlog-managed data.
- Verify every successful write.
- Preserve uncertainty and source context.
- Never claim a write succeeded without CLI evidence.

### SRS-SK-003: `nb-taste-learning`
`nb-taste-learning` MUST:
- Detect possible learning signals.
- Exclude one-off requirements and bug-specific facts.
- Check existing Taste and official Decisions.
- Create a proposal before changing active Taste.
- Wait for explicit approval.
- Store one atomic Taste per record.
- Detect conflicts and report them.
- Never silently change an official Decision.

### SRS-SK-004: Reference loading
The skill MUST load a reference only when the requested operation needs it. Example:
- Create task → `backlog-write.md`, `task-lifecycle.md`, `writing-standards.md`.
- Read task → `backlog-read.md`.
- Add implementation comment → `backlog-write.md`, `task-lifecycle.md`.
- Create doc → `backlog-write.md`, `artifact-mapping.md`, relevant template.
- Taste operation → `nb-taste-learning` references.

## 7. Backlog CLI Integration

### 7.1 Mandatory startup procedure

At the start of a Backlog operation, the agent MUST:

```bash
backlog --version
backlog agent-instructions
```

If the command is not available, stop and report that Backlog CLI is missing. Do not attempt file edits as a fallback.

The agent MUST read the instructions relevant to the operation. Depending on the installed version, use the available instruction command and inspect help:

```bash
backlog instructions --help
backlog agent-instructions --help
backlog <command> --help
```

The upstream repository currently documents lifecycle-specific guidance, including task creation, execution, and finalization. The exact instruction subcommand syntax MUST be checked against the installed version. Do not hardcode a subcommand that the installed CLI does not expose.

For unfamiliar operations:

```bash
backlog task --help
backlog doc --help
backlog decision --help
backlog search --help
```

### 7.2 CLI installation reference

The Backlog.md upstream CLI documentation describes global installation:

```bash
npm install -g backlog.md
```

Or one-off execution:

```bash
npx backlog.md <command>
```

Do NOT use `npx backlog <command>` as an assumed equivalent. Upstream documentation warns that this can resolve to an unrelated npm package when Backlog.md is not installed.

NBS does not install or upgrade Backlog CLI automatically. The user or project setup process manages the CLI installation.

### 7.3 General CLI rules

1. Use `backlog` CLI for all managed Backlog data.
2. Never directly edit task, docs, decision, draft, or milestone files.
3. Use `--plain` for human-readable non-interactive output.
4. Use `--json` for structured output where supported.
5. Do not combine `--plain` and `--json`.
6. Use `--help` before unfamiliar commands.
7. Inspect stdout, stderr, and exit status.
8. After writes, read the record again.
9. Do not blindly retry a failed write. First inspect whether the data was saved.
10. Do not run destructive commands unless the user explicitly asks and the impact is clear.

### 7.4 Task commands

#### Create task

```bash
backlog task create "Add user authentication"
```

With description and acceptance criteria:

```bash
backlog task create "Add user authentication" \
  -d "Allow registered users to sign in securely." \
  --ac "User can sign in with valid credentials" \
  --ac "Invalid credentials show a safe error"
```

With metadata:

```bash
backlog task create "Add user authentication" \
  -d "Allow registered users to sign in securely." \
  -s "To Do" \
  --priority high \
  -l authentication,backend \
  --ac "User can sign in with valid credentials" \
  --ac "Invalid credentials show a safe error"
```

Create subtask:

```bash
backlog task create -p TASK-42 "Add login form validation"
```

The `-p` option sets the parent task. Do not confuse it with `--dep`, which sets dependencies.

Create with dependency:

```bash
backlog task create "Add login UI" --dep TASK-41
```

Use only options confirmed by the installed version:

```bash
backlog task create --help
```

#### Search and list tasks

```bash
backlog task list --plain
backlog task list --search "authentication" --plain
backlog task list --status "To Do" --plain
backlog task list --parent TASK-42 --plain
backlog search "authentication" --type task --plain
```

Structured output:

```bash
backlog task list --json
backlog task TASK-42 --json
backlog search "authentication" --json
```

#### Read task

```bash
backlog task TASK-42 --plain
```

Or:

```bash
backlog task view TASK-42 --plain
```

For structured output:

```bash
backlog task view TASK-42 --json
```

Task detail should be used to inspect description, acceptance criteria, plan, notes, comments, questions, dependencies, subtasks, linked docs, and workflow history where the installed version exposes them.

#### Update task

```bash
backlog task edit TASK-42 -t "Updated title"
backlog task edit TASK-42 -d "Updated description"
backlog task edit TASK-42 -s "In Progress"
backlog task edit TASK-42 --priority high
backlog task edit TASK-42 --ac "New acceptance criterion"
backlog task edit TASK-42 --append-plan "Run integration tests"
```

Use `--add-*` and `--remove-*` flags when changing one item in a list. Plain list flags can replace the complete list. Do not accidentally overwrite existing labels, refs, docs, decisions, or dependencies.

#### Update status

```bash
backlog task edit TASK-42 -s "In Progress"
backlog task edit TASK-42 -s "Done"
```

The status values depend on project configuration. Read configured statuses or the task/agent instructions first. Do not assume `Done` is always the final status.

#### Comments and implementation notes

Append a comment:

```bash
backlog task edit TASK-42 \
  --comment "Implemented request validation and added unit tests." \
  --comment-author @agent
```

Append notes:

```bash
backlog task edit TASK-42 --append-notes "Added validation to the request handler."
```

Update final summary:

```bash
backlog task edit TASK-42 \
  --final-summary "Implemented validation and verified with automated tests."
```

Comments are append-only. Use comments for discussion, progress, test evidence, and handoff. Use implementation notes and final summary only when their meaning matches the information being recorded.

#### Acceptance criteria and Definition of Done

```bash
backlog task edit TASK-42 --check-ac 1
backlog task edit TASK-42 --uncheck-ac 1
backlog task edit TASK-42 --check-dod 1
```

Only check criteria when there is evidence that they are complete.

#### Dependencies

```bash
backlog task edit TASK-42 --add-dep TASK-41
backlog task edit TASK-42 --remove-dep TASK-41
```

A dependency means another task must be completed first. A parent-child relationship means a task is broken into subtasks.

#### Verify task write

```bash
backlog task TASK-42 --plain
```

For automation or structured checks:

```bash
backlog task TASK-42 --json
```

Compare returned values with the intended title, description, status, priority, parent, dependencies, AC, docs, and comments.

### 7.5 Docs commands

#### Create document

```bash
backlog doc create "NBS Product Requirements" -p product
```

Create under a nested folder:

```bash
backlog doc create "NBS Software Requirements" -p specifications
```

#### List, search, and read documents

```bash
backlog doc list --plain
backlog doc search "NBS" --plain
backlog doc view doc-1 --plain
backlog doc view doc-1 --json
```

For an ordinary Markdown file already inside the configured docs folder:

```bash
backlog doc view "./guides/setup.md" --plain
```

#### Update document

```bash
backlog doc edit doc-1 --title "NBS PRD"
backlog doc edit doc-1 --content "Updated Markdown content"
```

`--content` replaces the document body. Do not use it unless the full replacement body is ready. Preserve existing content when updating only part of a document. Inspect `backlog doc edit --help` for supported append or section operations in the installed version.

#### Verify document

```bash
backlog doc view doc-1 --plain
```

Do not assume that creating a document also links it to a task. Add the document reference to the task when appropriate:

```bash
backlog task edit TASK-42 --add-doc doc-1
```

### 7.6 Decisions commands

#### List and search

```bash
backlog decision list --plain
backlog decision search "database" --plain
```

#### Create proposed decision

```bash
backlog decision create "Use PostgreSQL for primary database" \
  --context "The application requires relational data and transactions." \
  --decision "Use PostgreSQL." \
  --consequences "The project must provide backup and migration procedures." \
  --alternatives "SQLite"
```

A decision MUST remain proposed until user approval.

#### Read decision

```bash
backlog decision view decision-1 --plain
```

#### Accept or reject

```bash
backlog decision accept decision-1
backlog decision reject decision-1
```

Only execute acceptance after explicit user approval.

#### Update or supersede

```bash
backlog decision edit decision-1 -t "Updated decision title"
backlog decision supersede decision-1 "Use a new database" --decision "Use another database"
```

Do not silently supersede an accepted decision. Explain the impact and ask for approval first.

#### Verify decision

```bash
backlog decision view decision-1 --plain
```

### 7.7 Search across Backlog

```bash
backlog search "authentication" --plain
backlog search "authentication" --type task,document --plain
backlog search "authentication" --json
```

Search before creating tasks or docs when there is a reasonable chance the item already exists.

### 7.8 Multi-line content and quoting

Backlog CLI preserves input literally. A string containing `\n` may remain the two literal characters rather than become a newline.

Preferred methods:
- Use real newline characters in a quoted argument if the agent runtime supports it.
- Use repeated `--append-*` flags for append operations.
- Inspect shell-specific quoting rules.
- Quote literal Markdown backticks safely. In Bash-like shells, single quotes are often the safest option when the content contains backticks.

Example:

```bash
backlog task create 'Document `backlog task create` usage' \
  --ac 'The guide shows `backlog task create` as a literal command'
```

Do not assume Bash quoting works in PowerShell or in every agent sandbox.

### 7.9 Version and command validation

The command examples above are an upstream reference, not a guarantee that every installed version exposes identical flags.

Before implementation:
1. Install or select a specific Backlog.md version.
2. Capture `backlog --version`.
3. Capture relevant `--help` output.
4. Run safe read commands.
5. Run write tests in a temporary test project.
6. Record validated commands in `references/backlog-read.md` and `references/backlog-write.md`.
7. Mark unsupported or changed commands.
8. Do not release with unverified command assumptions.

## 8. Operation Workflows

### 8.1 Create task workflow

```text
User request
   |
   v
Understand request and context
   |
   v
Separate facts / decisions / assumptions / questions
   |
   v
Search existing tasks
   |
   +---- Similar task exists? ---- Yes ----> Read task and decide update vs new
   |                                      |
   No                                     v
   |                                  Confirm intent
   v
Choose template depth
   |
   v
Build task content
   |
   v
Run CLI create
   |
   v
Read task again
   |
   v
Compare with intended content
   |
   v
Report task ID and result
```

Before creating:
- Search by key phrase and synonyms.
- Read likely matches.
- Do not merge distinct scopes just because titles look similar.
- If intent is unclear whether to create or update, ask one focused question.
- Do not create a task when essential requirements are unknown and cannot be safely marked as open questions.

### 8.2 Read task workflow

1. Resolve task ID or search by query.
2. Read task detail.
3. Read subtasks if the task has children.
4. Read dependencies when execution order or blockers matter.
5. Read comments and questions when lifecycle context matters.
6. Read linked Docs and Decisions when they affect the task.
7. Summarize only relevant context.
8. Do not mutate data.

### 8.3 Create subtask workflow

1. Read parent task.
2. Identify independently verifiable work units.
3. Keep each subtask focused on one outcome.
4. Create using `backlog task create -p <parent-id>`.
5. Add dependency only when a subtask must wait for another.
6. Read parent and children again.
7. Report IDs and relationship.

### 8.4 Update task workflow

1. Read current task.
2. Identify requested fields.
3. Preserve fields not mentioned by the user.
4. Use `--add-*` or `--remove-*` for incremental list changes.
5. Use replacement flags only when the full new list is known.
6. Execute CLI update.
7. Read task again.
8. Report changed fields and any failure.

### 8.5 Comment workflow

Choose destination by information type:

| Information | Destination |
|---|---|
| Discussion or clarification | `--comment` |
| Implementation progress | Comment or implementation notes |
| Test result and evidence | Comment |
| Debugging findings | Comment |
| Final completion summary | `--final-summary` |
| Handoff to next agent | Comment using handoff template |

Do not write speculative progress as completed work.

### 8.6 Docs workflow

- PRD and SRS are standalone Docs.
- Reusable technical guidance belongs in Docs.
- Task-specific implementation and test notes belong in task comments.
- Link Docs to relevant tasks.
- Do not create a second document if a matching current document exists; update it when requested.

### 8.7 Decisions workflow

- Read current Decisions before proposing a conflicting choice.
- Use proposed status for a new decision.
- Accept only after explicit approval.
- Keep task-specific Q&A in the task.
- Promote Q&A to a Decision only if the answer establishes a broader project rule.
- Do not overwrite historical decisions.

## 9. Templates

Templates are content structures. They MUST be adapted to the task and not blindly filled with irrelevant headings.

### 9.1 Small task

```markdown
# <Outcome-oriented title>

## Context
<Why this task is needed>

## Expected Result
<Observable result>

## Acceptance Criteria
- [ ] <Testable criterion>
```

### 9.2 Medium task

```markdown
# <Outcome-oriented title>

## Background
<Relevant context>

## Problem
<Current problem>

## Objective
<What must change>

## Scope
- Included:
- Excluded:

## Implementation Notes
<Known technical constraints; do not invent decisions>

## Acceptance Criteria
- [ ] <Testable criterion>

## Open Questions
- <Only unresolved questions>
```

### 9.3 Large task

Large work should normally use a PRD and SRS in Docs, with the task acting as the execution entry point.

```markdown
# <Project or feature title>

## Background
## Problem Statement
## Goals
## Non-goals
## Scope
## Requirements
## Architecture / Technical References
## Risks
## Dependencies
## Documentation
## Acceptance Criteria
## Open Questions
```

### 9.4 Subtask

```markdown
# <Single outcome>

## Parent
<Parent task ID>

## Purpose
<Why this subtask exists>

## Work
<Bounded work>

## Acceptance Criteria
- [ ] <Verifiable result>

## Dependencies
<Only real prerequisites>
```

### 9.5 Implementation comment

```markdown
**Implementation update**

- Status:
- Work completed:
- Files changed:
- Important decisions:
- Remaining work:
- Evidence:
```

### 9.6 Testing comment

```markdown
**Testing update**

- Test scope:
- Command / procedure:
- Result:
- Evidence:
- Failed tests:
- Remaining risks:
```

### 9.7 Handoff comment

```markdown
**Handoff**

- Current state:
- Completed:
- Not completed:
- Relevant files:
- Decisions:
- Blockers:
- Next action:
- Verification evidence:
```

### 9.8 Decision

```markdown
# <Decision title>

## Context
<Why a decision is needed>

## Decision
<Proposed choice>

## Consequences
<Expected impact>

## Alternatives
<Options considered>

## Status
Proposed / Accepted / Rejected / Superseded
```

### 9.9 Taste proposal and record

Taste is stored as a Backlog Doc. Verified storage convention (Backlog CLI 2.0.6):

```text
backlog/docs/knowledge/taste/
├── active/     labels: taste, active
└── proposed/   labels: taste, proposed
```

Archived Taste uses `backlog doc archive <doc-N>` and keeps its ID and path. Do not create an `archived/` folder by hand.

The record identifier is the Backlog document ID (`doc-N`). Do not create `TASTE-001` IDs; use the title as the slug.

Metadata is a `## Metadata` section in the body, not a second YAML frontmatter block (the CLI owns frontmatter, and a second block is stored as body text).

Taste record:

```markdown
# <Taste title>

## Metadata
- Domain: architecture
- Scope: project
- Confidence: medium
- Source: explicit-correction
- Created: YYYY-MM-DD
- Updated: YYYY-MM-DD

## Trigger
<When this preference applies>

## Rule
<Concise actionable preference>

## Why
<Reason, if known>

## Evidence
<Conversation or task references>

## Exceptions
<Known exceptions>

## History
- YYYY-MM-DD: Proposed.
```

## 10. Taste Learning Rules

### 10.1 Valid signals
- Explicit correction.
- User edits that clearly express a preference.
- Rejection or revert with stated reason.
- Repeated corrections.
- Confirmed choice.
- Repeated technical or workflow pattern.

### 10.2 Invalid or weak signals
- One-time feature requirement.
- Bug-specific implementation detail.
- Temporary project constraint.
- Agent guess.
- Unconfirmed recommendation.
- One example that does not establish a stable preference.

### 10.3 Approval workflow

```text
Signal
  |
  v
Check evidence
  |
  v
Search existing Taste
  |
  v
Check official Decisions
  |
  v
Draft proposal
  |
  v
Ask user approval
  |
  +---- No ----> Keep as proposal or discard per user instruction
  |
 Yes
  |
  v
Write active Taste
  |
  v
Read back and verify
```

Approval MUST be explicit. Silence is not approval.

### 10.4 Conflict rules

- Official Decision has priority over Taste.
- Taste does not automatically change a task requirement.
- Conflicting Taste records must be reported.
- User decides which rule applies.
- Keep history when Taste changes.
- Never silently delete an active Taste.

## 11. Error Handling

| Error | Required behavior |
|---|---|
| Backlog CLI missing | Stop and report prerequisite |
| Not inside Backlog project | Stop; explain need to initialize or enter project |
| Unknown command/flag | Read `--help`; do not guess |
| Permission error | Report; do not bypass |
| Task not found | Search once; ask user if ambiguous |
| Duplicate candidate | Read candidate and ask/update based on intent |
| CLI write returns error | Inspect task/doc to check if partial save occurred before retry |
| Concurrent modification | Re-read latest record; reapply only requested change |
| Invalid status | Read project statuses; ask or choose only if unambiguous |
| Missing required detail | Ask one focused question or record as open question |
| Docs content replacement risk | Read current doc and prepare complete replacement before `--content` |
| Decision conflict | Stop and report conflict; ask user |
| Taste not approved | Do not activate or write as active |

Never retry a write blindly. Backlog documents that a file save can succeed even when a later Git commit fails. Inspect the record and `git status` before retrying.

## 12. Safety and Data Integrity

1. Do not edit Backlog-managed files directly.
2. Do not delete tasks, docs, or decisions unless explicitly requested.
3. Archive/delete are separate lifecycle operations. Explain impact before deletion.
4. Do not overwrite full lists with partial values.
5. Do not mark acceptance criteria complete without evidence.
6. Do not move task to final status while required criteria remain open unless user explicitly requests and the CLI supports a deliberate override.
7. Do not accept a Decision without explicit approval.
8. Do not activate Taste without explicit approval.
9. Preserve unknown information as open questions.
10. Never invent task IDs, document IDs, command flags, or CLI results.

## 13. Installation and Compatibility

### 13.1 Skills CLI

The upstream Skills CLI documents this basic command:

```bash
npx skills add <owner>/<repository>
```

Individual skill selection is commonly supported by:

```bash
npx skills add <owner>/<repository> --skill nb-master
npx skills add <owner>/<repository> --skill nb-taste-learning
```

The individual `--skill` syntax is included as the repository's intended install contract and MUST be verified against the selected Skills CLI release before publication.

Do not publish unverified `--all`, update, or uninstall flags. Validate the current CLI help and document the exact supported commands.

### 13.2 Expected installation scenarios

- Install all available NBS skills.
- Install `nb-master` only.
- Install `nb-taste-learning` only.
- Update installed skills.
- Remove installed skills.
- Detect skill in target runtime.

### 13.3 Runtime test matrix

| Runtime | Install | Discover skill | Load references | Execute CLI workflow | Status |
|---|---:|---:|---:|---:|---|
| OpenCode | Required | Required | Required | Required | Tested (2.6.7, 2026-12-25) |
| OMP | Required | Required | Required | Required | Install + discovery tested (19.8.8); CLI workflow pending |
| Hermes | Required | Required | Required | Required | Not tested (not installed) |

Do not mark a runtime supported until all required checks pass.

## 14. Test Plan

### 14.1 Skill packaging
- [x] Both skill directories exist.
- [x] Directory name matches `name` in frontmatter.
- [x] `SKILL.md` frontmatter parses.
- [x] All referenced files exist.
- [x] References are loaded only when needed.
- [x] No stale reference to removed skills.

### 14.2 Backlog CLI capability
- [x] Detect CLI version.
- [x] Read agent instructions.
- [x] Read command help.
- [x] Create task in temporary project.
- [x] Read task.
- [x] Search task.
- [x] Update task.
- [x] Create subtask.
- [x] Add comment.
- [x] Update notes/final summary.
- [x] Create/read/update doc.
- [x] Create/read/accept/reject decision.
- [x] Verify all writes.
- [x] Confirm direct file editing is not used.

### 14.3 Functional workflows
- [x] Create a small task from conversation context.
- [x] Create a medium task with AC and scope.
- [x] Create a large task linked to PRD/SRS Docs.
- [x] Detect an existing task and avoid duplicate.
- [x] Read task with subtasks and dependencies.
- [x] Create multiple subtasks under one parent.
- [x] Add implementation progress comment.
- [x] Add test evidence comment.
- [x] Add handoff comment.
- [x] Update task without overwriting unrelated fields.
- [x] Search and read a related Decision.
- [x] Verify write result.

### 14.4 Taste Learning
- [x] Detect explicit correction.
- [x] Detect repeated preference.
- [x] Ignore one-time requirement.
- [x] Ignore project-specific bug as global Taste.
- [x] Search existing Taste before proposal.
- [x] Detect conflict with Decision.
- [x] Ask approval.
- [x] Do not activate when rejected.
- [x] Save after approval.
- [x] Read back saved Taste.
- [x] Preserve history during update.

### 14.5 Error and recovery
- [x] CLI missing.
- [x] Wrong working directory.
- [x] Unknown command.
- [x] Unknown flag.
- [x] Task not found.
- [x] Duplicate task.
- [x] Permission denied.
- [x] Concurrent update.
- [ ] Partial save / failed Git commit.
- [x] Invalid status.
- [x] Decision conflict.
- [x] Taste conflict.

### 14.6 Installation and runtime
- [ ] Install all skills.
- [ ] Install one skill.
- [ ] Update skills.
- [ ] Remove skills.
- [x] OpenCode runtime test.
- [ ] OMP runtime test.
- [ ] Hermes runtime test.

## 15. Traceability Matrix

| PRD Requirement | SRS Section | Test Area |
|---|---|---|
| PR-01 Single entry point | 6.2 | Functional workflows |
| PR-02 Context-aware task creation | 8.1, 9 | Create task |
| PR-03 Duplicate detection | 8.1 | Duplicate task |
| PR-04 Adaptive template | 9 | Small/medium/large task |
| PR-05 Task read | 7.4, 8.2 | Read task |
| PR-06 Subtask support | 7.4, 8.3 | Create subtasks |
| PR-07 Comments and lifecycle notes | 7.4, 8.5 | Comment workflows |
| PR-08 Docs management | 7.5, 8.6 | Docs operations |
| PR-09 Decisions management | 7.6, 8.7 | Decision operations |
| PR-10 CLI-only operations | 7.3 | CLI capability |
| PR-11 Write verification | 8 | All write workflows |
| PR-12 Taste approval | 10 | Taste Learning |
| PR-13 Taste separation | 10 | Decision conflict |
| PR-14 Skill portability | 6, 13 | Runtime tests |
| PR-15 Installation | 13 | Installation tests |

## 16. Implementation Sequence

Coding agent MUST follow this sequence:

### Task group A — Repository foundation
1. Create repository structure.
2. Add `README.md`, `LICENSE`, `AGENTS.md`.
3. Add both skill directories.
4. Validate Agent Skills frontmatter and paths.

### Task group B — Backlog CLI validation
1. Detect and record CLI version.
2. Read official agent instructions.
3. Validate task commands.
4. Validate docs commands.
5. Validate decision commands.
6. Record supported flags and limitations.
7. Add CLI references based on verified behavior.

### Task group C — `nb-master`
1. Implement skill entry and intent routing.
2. Add read/search reference.
3. Add write reference.
4. Add task lifecycle reference.
5. Add artifact mapping.
6. Add writing standards.
7. Add templates.
8. Implement duplicate detection workflow.
9. Implement read-after-write verification.
10. Test each operation.

### Task group D — `nb-taste-learning`
1. Define learning signal rules.
2. Define Taste proposal and record templates.
3. Define storage path.
4. Implement approval flow.
5. Implement conflict checks.
6. Test save/read/update/archive.

### Task group E — Release readiness
1. Validate Skills CLI installation.
2. Validate each target runtime.
3. Review documentation.
4. Review token efficiency.
5. Run end-to-end tests.
6. Publish only verified compatibility claims.

## 17. Definition of Done

NBS implementation is complete when:

- Both skills are valid and discoverable.
- `nb-master` supports all required Backlog read/write operations.
- CLI command references match the tested version.
- Templates produce consistent and useful content.
- All write operations are verified.
- No Backlog-managed data is edited directly.
- Taste requires explicit approval.
- Taste and Decisions remain separate.
- Installation tests pass.
- Runtime compatibility is reported truthfully.
- README and references are complete.
- All acceptance tests pass or documented exceptions are approved.

## 18. Open Validation Items

1. Exact Backlog.md CLI version for initial support. — Resolved: 2.0.6.
2. Exact Skills CLI version and verified install/update/remove syntax. — Resolved: 1.12.2; see `docs/NBS-Phase4-validation-v0.1.md`.
3. Whether installed Backlog version exposes the same docs/decision commands shown here. — Verified on 2.0.6.
4. Final Taste path and stable record identifier convention. — Resolved: `knowledge/taste/active|proposed`, ID = Backlog `doc-N`.
5. First runtime to be used as release gate. — OpenCode 2.6.7 (tested fully). OMP/Hermes full tests skipped for v0.1 (user decision 2026-12-25).
6. Whether the repository owner/name is confirmed as `mdhb2/nalar-backlog-skills`. — Verified install works from this GitHub source.
7. OMP reference loading and CLI workflow. — Pending; `omp -p` hit a provider free-usage limit.
8. Hermes runtime. — Not tested; binary not installed.

## 19. External References

- Backlog.md CLI reference: https://github.com/MrLesk/Backlog.md/blob/main/CLI-INSTRUCTIONS.md
- Backlog.md agent instructions: https://github.com/MrLesk/Backlog.md/blob/main/AGENTS.md
- Backlog.md repository: https://github.com/MrLesk/Backlog.md
- Skills CLI documentation: https://www.skills.sh/docs/cli

CLI behavior and options can change. Validate all commands against the actual installed version before release.
