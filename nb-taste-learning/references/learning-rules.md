# Learning rules

## Valid signals

- Explicit correction: user states a preference directly ("always use X", "don't do Y").
- User edit that clearly expresses a preference.
- Rejection or revert with a stated reason.
- Repeated corrections: same preference appears in 2 or more separate events.
- Confirmed choice: user picks an option when alternatives were presented.
- Repeated technical or workflow pattern.

## Weak or invalid signals

- One-time feature requirement.
- Bug-specific implementation detail.
- Temporary project constraint.
- Agent guess or unconfirmed recommendation.
- One example that does not establish a stable preference.

If only weak signals exist: do not draft a proposal. A single occurrence is enough only for an explicit correction or a confirmed choice.

## What a signal must establish

- Trigger: when the preference applies.
- Rule: one concise, actionable preference.
- Scope: `project` or `global` (user-wide).
- Domain: architecture, workflow, communication, documentation, testing, ui, other.
- Evidence: conversation quote, task/doc/decision reference, or event description.
- Why: reason if the user gave one; never invent it.
- Exceptions: known exceptions, if any.

## Exclusions

- Official project rules belong in Decisions (`nb-master`), not Taste.
- Task-specific requirements stay in the task or its Q&A.
- Before proposing, search existing Taste and accepted Decisions (see `taste-format.md` and `conflict-resolution.md`).
- If the signal matches an existing active Taste, propose an update to that record, not a duplicate.
