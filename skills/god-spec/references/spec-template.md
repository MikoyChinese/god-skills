# Behavioral Contract Template

Use only applicable sections. Prefer precise examples over exhaustive user-story lists.

```markdown
# <Outcome-oriented title>

## Problem

<The user, operator, or caller problem in current behavior.>

## Desired Outcome

<What becomes possible or reliable after the change.>

## Actors and Boundaries

- <Actor/caller and what it controls>
- <System boundary and what remains external>

## Current Behavior

<Only facts needed to understand the change.>

## Expected Behavior

<Observable behavior in domain language.>

## Acceptance Criteria

| ID | Given / When | Observable Result | Evidence |
| --- | --- | --- | --- |
| AC-1 | <condition and action> | <success or failure behavior> | <test, command, inspection, or UAT> |

## Decisions

- <Decision and rationale>

## Constraints

- <Compatibility, policy, platform, or operational constraint>

## Applicable Quality Attributes

- Compatibility: <requirement or not applicable>
- Data and migration: <requirement or not applicable>
- Security and privacy: <requirement or not applicable>
- Accessibility and UX: <requirement or not applicable>
- Performance: <requirement or not applicable>
- Operations and observability: <requirement or not applicable>
- Rollout and rollback: <requirement or not applicable>

## Out of Scope

- <Explicitly excluded adjacent work>

## Risks and Open Questions

- <Risk, owner, and whether it blocks implementation>

## Verification Notes

- <Existing test seam or prior art>
- <Manual or environment-specific acceptance evidence>
```

Do not copy repository history, research notes, ADR bodies, or implementation plans into this document. Link to their durable owners.
