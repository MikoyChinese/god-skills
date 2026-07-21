---
name: god-help
description: Orchestrate a risk-scaled software delivery workflow from clarification through verified completion. Use when the user explicitly asks to run the god workflow, wants a feature or refactor taken through multiple delivery phases, or needs help choosing how much process a coding task deserves. Do not use for a pure explanation, a research-only request, or a trivial command that has no code-delivery lifecycle.
---

# God Help

Run one thin delivery spine and add ceremony only when risk earns it.

Treat the user's requested endpoint as a hard upper bound. "Plan only," "review only," and "analysis only" must stop at that phase even when the selected lane normally continues further.

## Establish Local Authority

Before choosing a lane:

1. Read repository instructions and relevant durable docs.
2. Inspect the working tree and preserve unrelated changes.
3. Read the current implementation, nearby tests, and recent conventions.
4. Discover exact verification commands; never guess them.
5. Let repository rules override this skill and every child skill.

## Choose One Lane

Read [risk-lanes.md](references/risk-lanes.md) when the lane is not obvious.

### Quick

Use for clear, local, reversible changes with low blast radius.

`compact contract -> one slice -> implement -> targeted checks -> review`

Keep the contract in the conversation. Do not create a spec or ticket file unless the user asks.

### Standard

Use for new behavior, cross-module work, meaningful ambiguity, or changes that need more than one vertical slice.

`$god-spec -> $god-plan -> $god-implement per slice -> $god-review`

Persist a spec or tickets only when the repository already has a convention, the work crosses sessions, or several people or agents need the artifact.

### High Risk

Use for security, authorization, data migration, public compatibility, concurrency, irreversible operations, core architecture, or large blast radius.

`$god-spec -> $god-plan with execution contract -> optional independent advice -> isolated $god-handoff -> independent $god-review -> human merge/release gate`

Do not delegate automatically. Explain why independent execution or review reduces a concrete risk first.

## Route the Work

- Use `$god-spec` when behavior, boundaries, or decisions are unclear.
- Use `$god-plan` when work needs multiple slices, dependencies, or a high-risk execution contract.
- Use `$god-debug` instead of ordinary implementation when the cause of a failure is unknown.
- Use `$god-implement` for one approved vertical slice.
- Use `$god-review` before completion.
- Use `$god-handoff` only for explicit delegation, a context boundary, or justified isolation.

Do not generate parallel artifacts that restate the same decision.

## Preserve Artifact Ownership

- **Spec:** why the change exists and what observable behavior must hold.
- **Plan or tickets:** delivery order, dependencies, and per-slice acceptance.
- **Handoff:** execution context, scope, checks, and stop conditions.
- **Diff and command output:** what actually changed and what was verified.

Update the owning artifact when a decision changes. Never create a competing source of truth.

## Enforce Phase Gates

Do not advance until the current gate is satisfied:

1. **Contract gate:** expected behavior, acceptance criteria, and out-of-scope boundaries are clear enough for the lane.
2. **Plan gate:** each planned slice is independently verifiable and its blockers are known.
3. **Implementation gate:** the slice passes its targeted checks and deviations are recorded.
4. **Review gate:** contract fidelity, repository standards, and applicable acceptance dimensions pass.

When a gate fails, return to the owning phase. Do not patch ambiguity downstream.

## Keep Human Control at Real Decisions

Ask the user only for decisions that cannot be derived from the repository or environment. Give a recommendation and rationale for each decision. Require explicit human approval for irreversible changes, material scope changes, merge, rollout, and release.

## Finish

Report:

- the lane used and why;
- the behavior delivered;
- files or artifacts changed;
- verification commands and outcomes;
- deviations, residual risks, and any unverified acceptance dimensions.

Do not claim success from agent consensus alone. Ground completion in code, commands, and observable behavior.
