---
name: god-handoff
description: Transfer the current discussion, analysis, plan, research, review, or implementation task to exactly one fresh native subagent with a self-contained briefing. Use only when the user explicitly asks to hand off or continue the current task in a fresh subagent context.
---

# God Handoff

Transfer who continues the work without changing what the request means. This skill is user-invoked only; its explicit invocation authorizes creation of exactly one fresh subagent.

## Prepare the handoff

1. Extract the current task semantics and requested endpoint from the conversation and repository. Preserve the user's terminology and constraints.
2. Determine permitted actions directly from the request and include the exact permitted-actions statement in every briefing:
   - Analysis, planning, research, and review: read and analyze only; do not modify state.
   - Implementation and explicitly requested fixes: modify files only within the stated scope.
   - Refactoring: preserve behavior.
   - Verification: do not repair unless repair was requested.
3. Ask one focused question only if the request does not establish what to produce, whether modification is allowed, what scope may change, or how completion is determined. Do not invent a selection taxonomy.
4. Check the applicable preconditions below. Stop if a material decision is missing, the requested scope materially expands, or no trustworthy verification signal is available.
5. Read [handoff-template.md](references/handoff-template.md), fill every applicable section, and make the briefing self-contained. Reference accessible specs, tasks, issues, ADRs, commits, and diffs rather than duplicating them. Inline uncommitted requirements or facts the receiver cannot otherwise access. Redact credentials, tokens, passwords, PII, and unrelated sensitive context.

## Preconditions

For analysis, planning, research, review, or continuing a discussion, require a clear question or task, relevant context, and an expected output. An approved spec is not required merely to transfer unfinished thinking.

For implementation or other mutation, additionally confirm clear expected behavior and acceptance criteria, complete blockers, known in-scope and protected areas, repository-derived verification commands and expected signals, preservation of unrelated and uncommitted changes, and a workspace that can be used without conflicting ownership.

## Launch exactly one receiver

Use the harness's native subagent capability (`collaboration.spawn_agent` or its current equivalent), with a fresh or non-inherited context when supported. Launch exactly one receiver with the complete briefing as its initial prompt. Use the default model and provider unless the user explicitly requests another available option. Do not require Paseo, a daemon, provider preferences, or an external CLI.

Use the current workspace for read-only work. For mutation work, give the receiver exclusive ownership of the stated files or area while it works and preserve unrelated changes. Use isolated execution only when the harness supports it and concrete risk or conflicting ownership justifies it. Stop and explain the conflict if the available workspace cannot be used safely.

Report returned agent and workspace identifiers when available. If creation fails or is unavailable, do not claim success: return the complete briefing and state clearly that no subagent was launched. Do not launch replacements, parallel receivers, or retry loops.

## Receive and verify

Use completion notifications instead of polling. Do not claim the original task is complete while the receiver is running.

When it returns, independently inspect the result:

- Analysis, planning, or research: check that it answers the original question, cites available evidence, and identifies uncertainty.
- Implementation, fixes, or refactoring: inspect the actual diff, check scope and protected boundaries, and run or confirm the required verification commands.
- Review: check findings against the actual diff, contract, and repository rules.

Never accept the receiver's summary as sufficient evidence. Send at most one bounded follow-up only when the original task remains clear and the gap is mechanical. Stop for missing decisions, scope expansion, protected-boundary changes, or unavailable verification.

Finish code changes through `$god-review`. Preserve existing gates around commit, merge, push, deployment, release, and irreversible operations.
