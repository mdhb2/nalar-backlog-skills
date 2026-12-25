# AGENTS.md — Nalar Backlog Skills

## Source of truth
Before any planning, implementation, review, or test:
1. Read `docs/NBS-PRD-v0.1.md` for product goals, scope, and requirements.
2. Read `docs/NBS-SRS-v0.1.md` for architecture, skill contracts, CLI workflows, and tests.
3. Check relevant sections again before changing related files.

Use approved project decisions as higher priority than these draft documents. If PRD and SRS conflict, or a requirement is unclear, do not guess: report the conflict and ask for a decision. Treat every open item and unverified command in the documents as unresolved.

## Product boundaries
- Build only two skills: `nb-master` and `nb-taste-learning`.
- `nb-master` is the single entry point for Backlog operations.
- Keep references and templates inside their owning skill; they are not standalone skills.
- NBS records and manages project information. It is not a coding agent, orchestrator, or replacement for Backlog.md.
- Do not add MCP, databases, indexes, wrappers, or extra skills unless an approved requirement needs them.

## Development guardrails
- Keep changes small, simple, portable, and token-efficient.
- Follow the repository structure and requirements in the PRD/SRS.
- Keep `SKILL.md` concise. Put detailed procedures in references and reusable formats in templates. Load only what the current operation needs.
- Do not add features or change scope, architecture, naming, or data conventions without approval.
- Do not claim runtime support without testing that runtime.
- Do not treat assumptions, recommendations, or open questions as approved decisions.

## Backlog data safety
- Use the official Backlog CLI for all Backlog-managed data. Never edit managed Backlog files directly.
- Check `backlog --version`, read `backlog agent-instructions`, and inspect relevant `--help` before using unfamiliar commands.
- Validate commands against the installed CLI. Documentation examples are not proof that a command works in this environment.
- Inspect command output and exit status. After every successful write, read the record back and verify it.
- After a failed write, inspect the current record before retrying. Never retry blindly.
- Do not perform destructive operations unless the user explicitly requests them and the impact is clear.

## Taste safety
- Keep Taste separate from official project Decisions.
- A one-off requirement, task detail, or bug is not a Taste.
- Check existing Taste and Decisions before proposing a new Taste.
- Present evidence-based proposals and get explicit user approval before creating, changing, or activating Taste.
- Never silently change an approved Taste or official Decision.

## Completion standard
For each change:
1. State the requirement addressed.
2. Make the smallest suitable change.
3. Run relevant validation or tests.
4. Report changed files, test results, and remaining gaps.
5. Do not claim success without evidence.

Stop and ask only when a decision can change product scope, architecture, data, or user-approved behavior. Otherwise, use the simplest reversible choice and report it.
