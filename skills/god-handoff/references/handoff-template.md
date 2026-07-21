# Handoff Briefing Template

Write for a target with zero conversation context. Reference durable artifacts; inline only facts the target cannot otherwise access.

```markdown
# Task

<Imperative, outcome-oriented instruction.>

## Why

<User or system problem and why this task exists.>

## Owning Contract

- Spec or issue: <path or URL>
- Slice or ticket: <identifier>
- Acceptance criteria: <IDs>

## Repository Context

- Working directory: `<path>`
- Base revision: `<commit or branch>`
- Repository instructions: `<paths>`
- Relevant modules and their roles:
  - `<path>` - <role>

## Current State

<What is complete, failing, or uncommitted.>

## Decisions and Attempts

- <Decision and rationale>
- <Attempt and evidence for rejecting it>

## Scope

- In scope: <ownership areas or exact files when risk requires>
- Protected or out of scope: <behavior and areas that must remain unchanged>

## Verification

| Purpose | Command or Action | Expected Signal |
| --- | --- | --- |
| <behavior> | `<command>` | <specific result> |

## Stop Conditions

- <False assumption, missing decision, scope expansion, safety boundary, or unavailable signal that requires return>

## Return Format

- Status: COMPLETE | STOPPED
- Acceptance criteria: evidence per criterion
- Files changed: list
- Commands: command and actual outcome
- Deviations: explicit list
- Stopped because: evidence and decision required
```

## Role Suffixes

For an advisor or verifier, append:

```text
Analysis only. Do not edit, create, delete, commit, merge, push, deploy, or mutate external state.
```

For an executor, append:

```text
Implement only the assigned slice. Preserve unrelated changes. Do not merge, push, deploy, or perform irreversible operations without explicit approval.
```
