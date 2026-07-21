---
name: god-plan
description: Convert an approved behavioral contract into risk-aware, independently verifiable vertical delivery slices with blockers and execution checks. Use when a task spans multiple behaviors or modules, crosses sessions, needs coordinated tickets, or requires a high-risk implementation contract with scope, drift checks, and stop conditions. Do not create a plan for a single obvious edit that can be implemented and verified directly.
---

# God Plan

Normally reach this phase through `$god-help`; invoke it directly when the user explicitly wants a delivery plan.

Plan delivery without duplicating the spec or prematurely writing the implementation.

## Gather Planning Facts

1. Read the approved contract and its acceptance criteria.
2. Inspect relevant code, tests, repository rules, and exact verification commands.
3. Identify existing module boundaries and prior implementation patterns.
4. Identify unknowns that require research or a prototype before planning.
5. Determine whether the plan is standard or high risk.

Return to `$god-spec` when behavior is still ambiguous. Do not solve missing product decisions inside the plan.

## Slice Vertically

Create the narrowest slices that deliver complete observable behavior across every necessary layer.

Each slice must:

- be independently demonstrable or verifiable;
- fit in one fresh implementation context;
- leave the repository in a coherent state when completed;
- name its blockers;
- carry acceptance criteria derived from the spec;
- identify targeted feedback and verification.

Do not create separate database, API, and UI tickets for one behavior. For a wide mechanical refactor that cannot remain green as vertical slices, use expand -> migrate in bounded batches -> contract.

## Set the Right Precision

For standard work, provide likely code areas and behavioral seams without freezing exact file lists or code shapes prematurely.

For high-risk work, read [plan-template.md](references/plan-template.md) and add:

- baseline commit and drift check;
- exact in-scope and protected areas;
- load-bearing assumptions;
- per-step commands and expected results;
- stop conditions;
- rollback or recovery notes;
- independent review requirements.

Use code excerpts only when they encode a load-bearing fact. Prefer a stable symbol or contract reference.

## Review the Plan Before Publishing

Verify that:

- every acceptance criterion is delivered by at least one slice;
- no slice exists only to build an unused layer;
- dependency edges are necessary rather than convenient;
- parallel slices do not modify the same ownership area;
- verification commands are repository-derived;
- scope and process are proportional to risk;
- no artifact restates decisions owned by the spec.

Ask the user to resolve material granularity or sequencing choices. Do not ask for approval on obvious ordering.

## Publish Only When Needed

Use the repository's issue tracker or planning convention for cross-session or multi-actor work. Otherwise keep the plan in the active conversation. One plan or ticket set is the source of truth.

Hand one ready slice at a time to `$god-implement`, or use `$god-handoff` when delegation is justified.
