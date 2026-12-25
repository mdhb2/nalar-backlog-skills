# Nalar Backlog Skills (NBS)

Agent Skills that help AI coding agents read, create, and update project data in Backlog.md through the Backlog CLI.

Skills:
- `nb-master`: single entry point for tasks, subtasks, comments, docs, and decisions.
- `nb-taste-learning`: learns user preferences (Taste) from corrections and repeated signals, proposes them, and stores only user-approved Taste as Backlog Docs.

## Prerequisites
- Backlog.md CLI installed. Tested version: `2.0.6` (see `docs/NBS-CLI-validation-v0.1.md`). Install: `npm install -g backlog.md`. Do not use `npx backlog`; it can resolve to an unrelated package.
- Project initialized with `backlog init`.
- Node.js and npm (for the Skills CLI).

## Installation
```bash
# all skills
npx skills add mdhb2/nalar-backlog-skills --all
# one skill
npx skills add mdhb2/nalar-backlog-skills --skill nb-master
# list available skills without installing
npx skills add mdhb2/nalar-backlog-skills --list
```

Verified on 2026-12-25 with a local path source and with the GitHub source `mdhb2/nalar-backlog-skills` (`--list` and `-s nb-master`): `-s nb-master`, `-s '*'`, `--list`, `remove nb-master`, `update`. `update` reported no project skills to update for a local path source.

Update and removal:
```bash
npx skills update
npx skills remove nb-master
npx skills list
```

## Usage
Ask your agent to use `nb-master`, for example: "create a task for X with these acceptance criteria" or "show TASK-1 with its subtasks".

## Troubleshooting
- `backlog: command not found`: install Backlog.md CLI.
- `Initialization Required`: run `backlog init` in the project folder.
- Write result unclear: read the record back (`backlog task view <id> --json`) before retrying.

## Status
- Runtime support: OpenCode 2.6.7 tested for install, discovery, reference loading, and CLI workflow. OMP 19.8.8 tested for install and discovery only. Hermes not tested (not installed). See `docs/NBS-Phase4-validation-v0.1.md`.
- Version pin: Backlog.md CLI 2.0.6, Skills CLI 1.12.2.
- Phase 4 validation: see `docs/NBS-Phase4-validation-v0.1.md`.

## License
MIT. See [LICENSE](LICENSE).
