# Nalar Backlog Skills (NBS)

Agent Skills that help AI coding agents read, create, and update project data in Backlog.md through the Backlog CLI.

Skills:
- `nb-master`: single entry point for tasks, subtasks, comments, docs, and decisions.
- `nb-taste-learning`: proposes user preferences (Taste) for approval. Placeholder until Phase 3.

## Prerequisites
- Backlog.md CLI installed. Tested version: `2.0.6` (see `docs/NBS-CLI-validation-v0.1.md`). Install: `npm install -g backlog.md`. Do not use `npx backlog`; it can resolve to an unrelated package.
- Project initialized with `backlog init`.
- Node.js and npm (for the Skills CLI).

## Installation
```bash
npx skills add mdhb2/nalar-backlog-skills
```
Installing a single skill with `--skill` is the intended contract but is not yet verified against the Skills CLI. Verify with `npx skills add --help` before documenting it as supported.

Update and removal commands are not yet verified for this repository. Check `npx skills --help` (commands: `update`, `remove`, `list`).

## Usage
Ask your agent to use `nb-master`, for example: "create a task for X with these acceptance criteria" or "show TASK-1 with its subtasks".

## Troubleshooting
- `backlog: command not found`: install Backlog.md CLI.
- `Initialization Required`: run `backlog init` in the project folder.
- Write result unclear: read the record back (`backlog task view <id> --json`) before retrying.

## Status
- Runtime support: not yet tested for OpenCode, OMP, or Hermes. No runtime is marked supported.
- Version pin: pending (PRD §17).

## License
Pending: license not chosen yet.
