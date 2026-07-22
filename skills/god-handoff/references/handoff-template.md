# Handoff Briefing

Give this complete briefing to a fresh receiver. Omit a section only when it is genuinely not applicable. Keep references resolvable from the current workspace or explicitly inline the needed fact.

## Task and requested endpoint

- Task:
- Requested endpoint / definition of done:
- Output form:

## Permitted actions

State one exact line:

`Permitted actions: read and analyze only; do not modify state.`

or:

`Permitted actions: modify files only within the stated scope.`

Include behavior-preservation constraints for refactoring and the rule that verification does not include repair unless repair was requested.

## Why this exists

User goal, problem, and relevant motivation:

## Owning contract

Spec, task, issue, ADR, commit, or other contract, with paths/identifiers and the clauses that govern this handoff:

## Repository context

- Repository path:
- Base revision / fixed point:
- Applicable instructions (`AGENTS.md`, `CLAUDE.md`, and similar):
- Relevant files and symbols:
- Required tools or harness capabilities:

## Current state and uncommitted work

Describe the current implementation or discussion state, known diffs, user-owned changes to preserve, and workspace ownership. Do not include secrets or unrelated sensitive context.

## Resolved decisions and failed attempts

Record decisions, rejected alternatives, experiments, and failed commands with their evidence. Reference existing artifacts where possible.

## Acceptance criteria

- [ ]

## In-scope and protected behavior

- In scope:
- Protected files, interfaces, behavior, or gates:
- Refactoring constraints, if any:

## Verification

- Commands (derived from repository instructions):
- Expected signals:
- Evidence already collected:

## Stop conditions

Stop and report instead of guessing when a material decision is missing, scope expands, a protected boundary must change, ownership conflicts, or verification is unavailable or fails for an unexplained reason. Preserve existing gates around commit, merge, push, deployment, release, and irreversible operations.

## Required return format

Return:

1. Result against the requested endpoint.
2. Evidence, including paths, identifiers, commands, and outputs.
3. Actual files changed and a scope check (or state that no files changed).
4. Remaining uncertainty, blockers, or failed verification.
