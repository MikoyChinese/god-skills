---
name: god-spec
description: Turn the current conversation into a spec and publish it to the configured project issue tracker. Use after requirements have been discussed and should be synthesized without another interview.
---

# God Spec

Turn the current conversation and codebase understanding into a spec. Do not interview the user again; synthesize what is already known. If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` is missing, use `$god-help` to initialize the project first. If the current agent cannot invoke `$god-help`, stop and tell the user to run `$god-help` explicitly and request initialization, then rerun `$god-spec`.

## Process

1. Explore the repository if needed. Read the applicable domain glossary and ADRs following `docs/agents/domain.md`; use their vocabulary and respect recorded decisions.
2. Identify the public seams where the feature will be tested. Prefer existing seams, choose the highest practical seam, and minimize the number of new seams. Confirm the proposed seams with the user.
3. Write the spec below and publish it using `docs/agents/issue-tracker.md`. If the tracker supports labels, apply `ready-for-agent`; no further triage is needed.

## Spec template

```markdown
## Problem Statement

Describe the user's problem from the user's perspective.

## Solution

Describe the solution from the user's perspective.

## User Stories

Provide an extensive numbered list covering every aspect of the feature:

1. As a <actor>, I want <feature>, so that <benefit>.

## Implementation Decisions

Record decided modules and interfaces, technical clarifications, architecture, schema changes, API contracts, and interactions.

Do not include file paths or ordinary code snippets because they become stale. A prototype snippet may be included only when it captures a decision more precisely than prose; trim it to the decision-rich portion and identify it as prototype-derived.

## Testing Decisions

Describe behavior-focused tests, the agreed public seams/modules, and similar tests already present in the repository.

## Out of Scope

State what this spec intentionally excludes.

## Further Notes

Record any remaining relevant context.
```
