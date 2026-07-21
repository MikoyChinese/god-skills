---
name: god-spec
description: Clarify a software request and produce a concise behavioral contract with decisions, acceptance criteria, constraints, and scope. Use when requirements are ambiguous, a feature or refactor needs a PRD/spec, stakeholders need a shared definition of done, or god-help selects the standard or high-risk lane. Skip persistent documentation for clear, local, reversible changes unless the user requests it.
---

# God Spec

Normally reach this phase through `$god-help`; invoke it directly when the user explicitly wants a behavioral contract.

Turn an idea into an implementation-independent contract. End with shared understanding, not code.

## Discover Facts First

1. Read repository instructions, product or domain docs, existing specs, and relevant decisions.
2. Inspect current behavior and prior art in code and tests.
3. Use the repository's vocabulary. Surface conflicts between docs, code, and the user's terms.
4. Research facts that tools can answer instead of asking the user.

## Resolve Decisions

Separate facts from decisions.

- For each unresolved decision, ask one focused question when interaction is available.
- Include a recommended answer and its tradeoff.
- Do not ask questions whose answers are already in the repository.
- Do not silently settle product, policy, compatibility, or scope decisions.
- Use a throwaway prototype only when executable evidence is cheaper than further discussion.

Stop interviewing when the behavior is clear enough for the selected risk lane. Completeness is not a license to create speculative requirements.

## Write the Contract

Read [spec-template.md](references/spec-template.md) and keep only applicable sections.

Write observable outcomes rather than implementation steps. Acceptance criteria must identify:

- the actor or caller;
- the triggering condition;
- the observable success or failure result;
- the evidence that can verify it.

Include non-functional requirements only when the change makes them relevant. Explicitly consider compatibility, data, security, privacy, accessibility, performance, operations, rollout, and rollback; mark applicable items, not every item.

## Keep the Spec Stable

- Avoid file paths, line numbers, and code excerpts unless a stable public contract cannot be expressed clearly without them.
- Keep domain terms and irreversible decisions in their existing durable owners when the repository has them.
- Reference existing artifacts instead of copying them.
- Record unresolved questions explicitly. Do not hide them as implementation assumptions.

## Persist Deliberately

Follow the repository's spec or issue-tracker convention. If none exists, keep the contract in the conversation unless the user or orchestrator needs a cross-session artifact. Do not invent a documentation hierarchy for one task.

## Completion Gate

Finish when:

- the problem and desired outcome are distinct;
- acceptance criteria are observable and testable;
- decisions and constraints are explicit;
- out-of-scope behavior is named;
- material open questions are resolved or deliberately blocking;
- the user has confirmed any genuine product decisions.

Do not implement from this skill. Hand the approved contract to `$god-plan` or `$god-implement`.
