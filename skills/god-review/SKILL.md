---
name: god-review
description: Review a code change against its behavioral contract, repository standards, verification evidence, and applicable operational acceptance dimensions. Use for pull requests, branches, work-in-progress diffs, pre-merge checks, or the final gate in god-help. Review without editing by default; return actionable findings to the implementer unless the user explicitly requests fixes.
---

# God Review

Judge the change on independent axes so one kind of success cannot hide another kind of failure.

## Pin the Review Inputs

1. Resolve the fixed point or merge base and capture the exact diff.
2. Locate the owning spec, ticket, acceptance criteria, and recorded decisions.
3. Read repository coding, testing, compatibility, and release rules.
4. Collect the implementer's claimed verification evidence without trusting it yet.
5. Confirm the diff is non-empty and identify unrelated working-tree changes.

If no contract exists, state that the review can judge engineering quality but cannot prove requirement fidelity.

## Review Four Axes

### Contract

Check every acceptance criterion for missing, partial, incorrect, or unrequested behavior. Flag silent scope expansion and changed assumptions.

### Engineering

Check repository standards, ownership boundaries, error behavior, state modeling, compatibility, complexity, duplication, and maintainability. Skip formatting or static issues already enforced by tools unless the tool failed to run.

### Verification

Read new and changed tests. Confirm they exercise public behavior, can fail for the regression, and use an independent expected value. Re-run the targeted commands when feasible. Do not accept an agent's summary as evidence.

### Acceptance

Read [acceptance-matrix.md](references/acceptance-matrix.md) and select only dimensions made relevant by the change. Verify user-visible failure states, data and compatibility boundaries, security, UI/accessibility, performance, operations, rollout, and rollback where applicable.

## Use Independent Review Selectively

Review locally by default. For high-risk work, use fresh-context reviewers for genuinely independent axes, such as contract fidelity and security or data safety. Give each reviewer the raw diff, contract, and relevant repository rules. Require analysis only and do not let reviewers edit.

Do not add reviewers when they would repeat the same evidence or share the same blind spot.

## Report Findings First

Order findings by severity. For each finding include:

- the violated contract, repository rule, or observable risk;
- file and line evidence;
- concrete impact;
- the smallest acceptable correction or decision required.

Separate hard failures from judgment calls. Do not bury findings under a summary.

## Render a Verdict

- **PASS:** applicable acceptance criteria and checks pass; residual risks are explicit and acceptable.
- **REVISE:** fixable gaps remain; return specific evidence to `$god-implement` or `$god-debug`.
- **BLOCK:** the contract is wrong or missing, a protected boundary is at risk, verification is untrustworthy, or release requires an unresolved human decision.

The reviewer does not merge, deploy, or silently repair the diff. Human approval remains required where repository policy or the risk lane requires it.
