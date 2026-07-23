---
name: god-help
description: Explain which God Skill or workflow fits the user's situation, or initialize a repository with the issue-tracker and domain-document conventions those skills require. Use when the user explicitly invokes $god-help for routing guidance or project setup.
---

# God Help

Act as both a router over the skills in this repository and the one-time project initializer. When routing, recommend the next skill or flow to the user; do not invoke downstream skills on the user's behalf. Give the exact `$god-*` invocation and stop after the recommendation unless the user also explicitly asks to initialize the project.

## Route the work

Recommend this main flow for an idea that should become shipped code:

1. Tell the user to run `$god-grilling` to sharpen the idea in the current codebase while recording resolved domain language and durable decisions.
2. Explain whether the build appears to span multiple fresh sessions.
   - For multi-session work, recommend `$god-spec`, then `$god-tasks`. Recommend a fresh context for each unblocked task with `$god-implement`.
   - For small work whose questions are already settled, recommend `$god-implement` in the current context.
3. Explain that `$god-implement` finishes by invoking `$god-review` and commits only when explicitly required.

Keep grilling, spec creation, and task breakdown in one unbroken context so each phase retains the preceding reasoning. After tasks are published, clear context between implementations and work the dependency frontier: any task whose blockers are complete.

Recommend an entry point for direct requests as follows:

- An unclear plan, decision, or feature in a codebase: `$god-grilling`.
- A settled conversation that needs a PRD/spec: `$god-spec`.
- A plan or spec that needs vertical-slice tasks: `$god-tasks`.
- A concrete spec or task ready to build: `$god-implement`.
- A branch, PR, or diff that needs review against standards and intent: `$god-review`.
- An explicit request to transfer the current discussion or task to one fresh subagent: `$god-handoff`.
- A huge, foggy effort that cannot be held in one session: first identify and resolve decision questions across sessions, preserving a shared decision map; once the path is clear, rejoin at `$god-spec`. This repository intentionally has no separate wayfinding skill.
- A question needing runnable evidence before the plan can settle: build the smallest throwaway prototype that answers only that question, preserve the conclusion rather than the prototype, then return to `$god-grilling`. This repository intentionally has no separate prototype skill.

If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` is missing, tell the user that project initialization is required before the first engineering flow. Initialize it during the current invocation only when the user explicitly asks for setup; otherwise tell the user to run `$god-help` and request initialization.

## Initialize the project

This is prompt-driven. Explore, present findings, confirm choices, then write. Do not silently choose a materially different tracker or agent-instruction file.

### 1. Explore

Inspect:

- `git remote -v` and `.git/config`.
- The active agent's documented native root instruction file, plus other agent instruction files such as `AGENTS.md` and `CLAUDE.md` that may already exist.
- Root `CONTEXT.md` and `CONTEXT-MAP.md`.
- `docs/adr/`, `src/*/docs/adr/`, `docs/agents/`, and `.scratch/`.
- Monorepo signals such as `pnpm-workspace.yaml`, a `workspaces` field, or populated `packages/*/src/` directories.

### 2. Confirm configuration

Summarize what exists and what is missing. Ask one section at a time, leading with the recommended answer.

For the issue tracker, always present the available choices: GitHub Issues, local Markdown, or a user-described tracker such as Jira, Linear, or GitLab Issues. When a remote points to GitHub, recommend GitHub Issues first, but do not treat that recommendation as confirmation or hide the alternatives. Explain that `$god-spec`, `$god-tasks`, and `$god-review` use this choice. Record it in `docs/agents/issue-tracker.md`.

Default domain docs to single-context: root `CONTEXT.md` plus `docs/adr/`. Only offer multi-context, with root `CONTEXT-MAP.md` pointing to per-context files, when genuine monorepo signals exist.

### 3. Show the draft

Before writing, show the proposed `## Agent skills` block and the complete contents of `docs/agents/issue-tracker.md` and `docs/agents/domain.md`. Let the user revise them.

### 4. Write

Determine the native root instruction file for the agent currently running the skill; do not choose based only on which files already exist. Use `AGENTS.md` for Codex and `CLAUDE.md` for Claude Code. For another agent, use its documented native file. If the current agent or its native file cannot be identified reliably, ask the user which file to use.

Update the native file's existing `## Agent skills` block in place without changing surrounding user content. If that file does not exist, show its proposed contents and ask before creating it. Do not write the block into another agent's instruction file merely because that file already exists.

Use this block:

```markdown
## Agent skills

### Issue tracker

[One-line summary]. See `docs/agents/issue-tracker.md`.

### Domain docs

[One-line summary: single-context or multi-context]. See `docs/agents/domain.md`.
```

Seed the generated files from the matching bundled references:

- [issue-tracker-github.md](references/issue-tracker-github.md)
- [issue-tracker-local.md](references/issue-tracker-local.md)
- [domain.md](references/domain.md)

For another tracker, write its read, create, label/status, comment, close, and blocking-link workflows from the user's description.

### 5. Finish

Report which files were created or updated and that `$god-spec`, `$god-tasks`, `$god-implement`, and `$god-review` will consume them. The user can edit `docs/agents/*.md` directly later; rerun initialization only to switch trackers or reset the setup.
