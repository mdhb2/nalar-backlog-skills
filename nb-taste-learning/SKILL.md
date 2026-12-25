---
name: nb-taste-learning
description: Learn user preferences (Taste) from corrections and repeated signals in Backlog.md work. Use to propose a Taste, wait for explicit approval, store approved Taste separately from official Decisions, and update or archive existing Taste.
---

# nb-taste-learning

Maintain approved user preferences (Taste) as Backlog Docs. Use the `backlog` CLI only. Never edit Backlog-managed Markdown files directly.

## Startup (every operation)

1. `backlog --version`. If missing, stop and report that Backlog CLI is required.
2. `backlog agent-instructions`. If output contains "Initialization Required", stop and tell the user to run `backlog init`.

## Intent routing

| Intent | Load reference | Load template |
|---|---|---|
| Evaluate a signal, detect preference | `references/learning-rules.md` | none |
| Check existing Taste, storage, IDs | `references/taste-format.md` | none |
| Draft a Taste proposal | `references/learning-rules.md`, `references/taste-format.md` | `templates/taste-proposal.md` |
| Save approved Taste, activate proposal | `references/taste-format.md` | `templates/taste-record.md` |
| Update active Taste, archive | `references/taste-format.md` | `templates/taste-record.md` |
| Conflict with Taste or Decision | `references/conflict-resolution.md` | none |

Load only what the current operation needs.

## Core rules

1. Taste is not an official Decision and not a task requirement. Never store Taste as a Decision.
2. Before creating, changing, or activating a Taste, ask for explicit user approval. Silence is not approval.
3. Keep one atomic Taste per document.
4. Before proposing, check existing Taste (`backlog doc list --labels taste --plain`, `backlog doc list --search "<topic>" --plain`) and accepted Decisions (`backlog decision list -s accepted --plain`).
5. Ignore weak signals: one-off requirement, bug-specific detail, temporary constraint, agent guess. If unsure, do not propose.
6. Accepted Decision has priority over Taste. Report conflicts; do not resolve them silently.
7. Store Taste only as Backlog Docs under `knowledge/taste/proposed` or `knowledge/taste/active`. Archive with `backlog doc archive`, never by deleting the file.
8. Every write is followed by `backlog doc view <doc-N> --json`. Compare with intent before reporting success. After a failed write, inspect the record before retrying.
9. Never silently delete, overwrite, or drop History from an active Taste.

## Approval flow

1. Draft the proposal in conversation using `templates/taste-proposal.md`.
2. Show evidence, scope, conflicts, and the proposed rule. Ask one explicit approval question.
3. On explicit yes: create the record in `knowledge/taste/active` using `templates/taste-record.md`, read it back, report the `doc-N` ID.
4. On no: make no Backlog write. If the user asks to keep it pending, store it in `knowledge/taste/proposed` with labels `taste,proposed`.
5. To activate an existing proposal: read it, move to `active`, swap labels, append History, read back.

## Errors

- Unknown command or flag: run `backlog <command> --help`.
- Write error: `backlog doc view <doc-N> --json` and `git status`; report partial state before any retry.
- Conflicting Taste or Decision: stop and ask the user (see `references/conflict-resolution.md`).
