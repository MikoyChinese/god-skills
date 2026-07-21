---
name: god-implement
description: Implement one approved vertical slice with a tight, repository-specific feedback loop and evidence-based completion. Use when expected behavior and scope are clear enough to code a feature, refactor, migration step, or known bug fix. Use god-debug instead when the failure is not reproducible or the cause is still unknown.
---

# God Implement

Normally reach this phase through `$god-help`; invoke it directly when the user has already approved the slice and wants implementation.

Deliver one complete slice with the smallest coherent change.

## Prepare

1. Read repository instructions and relevant durable docs.
2. Read the contract, current slice, acceptance criteria, and blockers.
3. Inspect the working tree and preserve unrelated changes.
4. Read the live implementation, nearby tests, and a relevant exemplar.
5. Name the targeted verification commands and expected signal before editing.

If the contract or slice no longer matches reality, stop and return the new fact to the owning artifact. Do not silently reinterpret the requirement.

## Build the Feedback Loop

Choose the fastest reliable signal that proves the slice's behavior.

- For a regression, write or run a check that fails on the reported symptom first.
- For core logic or risky behavior, prefer test-first development through the public seam.
- For mechanical changes, existing checks may be sufficient; do not manufacture low-value tests.
- Test observable behavior, not private implementation or mock choreography.
- Use expected values from the contract, a worked example, or another independent source of truth.

Follow repository testing rules over generic TDD advice.

## Implement Vertically

Repeat:

1. Add one failing behavioral example when test-first is appropriate.
2. Make the smallest production change that satisfies it.
3. Run the targeted check.
4. Read the failure or output; do not infer success from exit status alone when assertions matter.
5. Continue to the next acceptance example.

Keep the slice coherent across necessary layers. Avoid speculative abstractions, drive-by cleanup, compatibility fallbacks, and unrelated formatting.

## Handle Surprises

Adapt minimally when reality differs in a non-load-bearing detail and record the deviation. Stop instead of improvising when:

- a product or policy decision is missing;
- a load-bearing assumption is false;
- the change requires a material scope expansion;
- a protected compatibility or data boundary would change;
- verification cannot produce a trustworthy signal.

Update the spec or plan before continuing after a material change.

## Verify Proportionally

Run targeted checks during development. At completion, run the repository-required type, lint, test, build, or behavioral checks that match the blast radius. Do not run a prohibited or impractical full suite merely because a generic workflow says to do so.

Inspect the final diff for accidental files, debug instrumentation, weak tests, and scope creep.

## Report Evidence

Report:

- acceptance criteria delivered;
- files changed;
- commands run and their actual outcomes;
- documented deviations;
- skipped or unavailable checks;
- residual risks for `$god-review`.

Do not delegate or create additional agents unless the user or orchestrator explicitly chose that path.
