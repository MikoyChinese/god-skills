---
name: god-handoff
description: Delegate or transfer a coding task with a self-contained execution contract, explicit scope, verification evidence, stop conditions, and lifecycle boundaries. Use when the user asks for a handoff or delegation, work must cross context windows, an isolated executor is justified, or a high-risk plan needs independent execution and review. Do not create another agent merely because the harness supports one.
---

# God Handoff

Normally reach this phase through `$god-help`; invoke it directly only when delegation or a context transfer is explicitly requested or justified by risk.

Treat delegation as a reliability decision, not a default source of parallelism.

## Confirm Preconditions

Before handing off:

1. Read repository instructions and current working-tree state.
2. Confirm the task has a behavioral contract or otherwise unambiguous acceptance criteria.
3. Confirm blockers are complete and verification commands are known.
4. Decide where the executor will work and how unrelated or uncommitted changes are preserved.
5. Confirm the target has the required tools, permissions, provider capability, and repository access.

Do not delegate ambiguity. Return to `$god-spec` or `$god-plan` first.

## Choose One Collaboration Shape

- **Advisor:** analysis-only second opinion; no edits.
- **Executor:** one agent owns implementation in one workspace or isolated worktree.
- **Verifier:** fresh context judges evidence after implementation; no edits.
- **Bounded loop:** repeat worker and verification only when at least one reliable machine or structured acceptance signal exists.

Do not assign two executors to the same files or ownership area. Parallelize independent work, not merely available work.

## Write the Briefing

Read [handoff-template.md](references/handoff-template.md). Make the briefing self-contained for a target with zero conversation context. Reference durable artifacts instead of duplicating them, but inline any uncommitted or otherwise inaccessible requirement that is necessary to act.

Preserve task semantics exactly: analysis remains analysis, a refactor preserves behavior, and a fix addresses the proven regression.

## Isolate and Bound Execution

Prefer an isolated worktree for high-risk or independently reviewed implementation. Name the base revision and account for dirty source changes before launch.

For loops:

- set both iteration and time limits;
- require a deterministic check whenever possible;
- separate worker and verifier roles;
- feed the previous failure reason and verification output into the next iteration;
- stop after two iterations without new evidence or meaningful progress;
- never use a loop to discover what the requirement means.

Keep merge, rollout, and irreversible operations behind a human gate.

## Supervise Without Micromanaging

Use completion notifications rather than polling when the harness supports them. Record agent, workspace, branch, and artifact identifiers so the work can be recovered. Interrupt only for a clear safety issue, changed requirement, or user request.

## Verify the Return

Treat the executor report as untrusted input:

1. Inspect changed files and the complete diff.
2. Re-run or independently confirm the required checks.
3. Compare behavior and scope against the owning contract.
4. Send gaps back with specific evidence and a bounded revision request.
5. Escalate unresolved contract or safety issues to the user.

Finish with `$god-review`; do not merge solely because the executor and verifier agree.
