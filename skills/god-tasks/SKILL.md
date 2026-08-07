---
name: god-tasks
description: Break a plan, spec, or conversation into tracer-bullet vertical-slice tasks with explicit blocking edges and publish them to the configured tracker. Use when approved work needs a dependency-aware implementation backlog.
---

# God Tasks

Break the plan, spec, or current conversation into tasks that each deliver a narrow, complete, verifiable behavior. If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` is missing, use `$god-help` to initialize the project first. If the current agent cannot invoke `$god-help`, stop and tell the user to run `$god-help` explicitly and request initialization, then rerun `$god-tasks`.

## 1. Gather context

Use the current conversation. If the user supplies a spec path, issue number, or URL, fetch and read its complete body and comments according to `docs/agents/issue-tracker.md`.

## 2. Explore when needed

Explore the codebase if it is not already understood. Read applicable glossaries and ADRs through `docs/agents/domain.md`; use their vocabulary and decisions. Look for prefactoring that makes the feature easier: make the change easy, then make the easy change.

## 3. Draft vertical slices

Each tracer-bullet task must:

- Cut a narrow but complete path through every needed layer, such as schema, API, UI, and tests.
- Be demoable or independently verifiable.
- Fit in one fresh context window.
- Declare every task that blocks it. No blockers means it can start immediately.

Sequence necessary prefactoring first.

Treat a wide mechanical refactor as an exception. Use expand-contract: add the new form alongside the old, migrate callers in independently green batches sized by blast radius, then remove the old form in a task blocked by every migration. If batches cannot remain green alone, use an integration branch and make them all block a final integrate-and-verify task.

## 4. Get approval

Present a numbered draft. For each task show:

- **Title**
- **Blocked by**
- **What it delivers**

Ask whether granularity is right, blocking edges are genuine, and any tasks should be merged or split. Iterate until the user approves.

## 5. Publish

Follow `docs/agents/issue-tracker.md`.

- For local Markdown, create one file per task at `.scratch/<feature-slug>/tasks/<NN>-<slug>.md`, starting at `01` in dependency order. Never combine tasks into one file.
- For a hosted tracker, create issues in dependency order so blockers have identifiers. Use native blocking or sub-issue relationships where supported; otherwise write explicit `Blocked by` references. Apply `ready-for-agent` when labels are supported.

Do not close or modify a parent issue. The execution frontier is every task whose blockers are complete.

Use this local template:

```markdown
# <NN> - <Task title>

**What to build:** <End-to-end behavior from the user's perspective.>

**Blocked by:** <Task numbers/titles, or "None - can start immediately".>

**Status:** ready-for-agent

- [ ] <Acceptance criterion>
```

Use this hosted issue template:

```markdown
## Parent

<Parent reference, if the source was an existing issue. Otherwise omit.>

## What to build

<End-to-end behavior from the user's perspective.>

## Acceptance criteria

- [ ] <Criterion>

## Blocked by

- <Blocking task reference, or "None - can start immediately".>
```

Avoid file paths and ordinary code snippets. Include a trimmed prototype-derived state machine, reducer, schema, or type shape only when it expresses a settled decision more precisely than prose, and label its origin.
