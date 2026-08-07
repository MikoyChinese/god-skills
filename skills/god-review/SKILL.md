---
name: god-review
description: "Review changes since a fixed point along two independent axes: repository standards and the originating spec. Use for branches, pull requests, work-in-progress changes, or requests to review since a commit, branch, tag, or merge-base."
---

# God Review

Review every change from a fixed point through the current worktree along two independent axes:

- **Standards**: conformance to documented repository standards and the smell baseline below.
- **Spec**: fidelity to the originating issue or spec.

Run both axes as parallel sub-agents when sub-agents are available so their contexts remain independent — dispatch them with the harness's subagent mechanism, one message with two calls where the harness supports it, and pick its most general-purpose agent for both: each must read files and run `git`, so a search-only agent is too narrow. Otherwise perform two separate passes and keep their findings separate. If `docs/agents/issue-tracker.md` is missing, use `$god-help` to initialize the project. If the current agent cannot invoke another skill, stop and tell the user to run `$god-help` explicitly, then rerun `$god-review`.

## 1. Pin the fixed point

Use the commit, branch, tag, or other ref supplied by the user. Ask for one if absent and resolve it with `git rev-parse`.

Capture the complete review corpus:

- Committed changes: `git diff --find-renames <fixed-point>...HEAD` and `git log <fixed-point>..HEAD --oneline`.
- Staged changes: `git diff --cached --find-renames`.
- Unstaged changes: `git diff --find-renames`.
- Untracked files: `git ls-files --others --exclude-standard`, followed by the relevant contents of each listed file.
- Worktree summary: `git status --short`.

Keep these sources distinguishable so a finding can identify whether it concerns committed or work-in-progress changes. Stop early only when the ref is invalid or every source is empty.

## 2. Find the spec

Search in order:

1. Issue references in commit messages; fetch them using `docs/agents/issue-tracker.md`.
2. A path supplied by the user.
3. A matching file under `docs/`, `specs/`, or `.scratch/`.
4. Ask the user. If no spec exists, skip that axis and report `no spec available`.

## 3. Find standards

Read repository files that define coding rules, such as `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, and `CONTRIBUTING.md`. Skip anything already enforced mechanically by tooling. A documented repository rule overrides the heuristic baseline below.

Treat every baseline smell as a judgement call, never a hard violation:

- **Mysterious Name**: a name does not reveal its purpose. Rename it; inability to name it suggests unclear design.
- **Duplicated Code**: the same logic shape appears in multiple changed locations. Extract the shared shape.
- **Feature Envy**: code reaches into another object's data more than its own. Move behavior toward the data.
- **Data Clumps**: the same fields or parameters travel together. Introduce a cohesive type.
- **Primitive Obsession**: a primitive stands in for a domain concept. Give the concept a small type.
- **Repeated Switches**: repeated conditionals branch on the same type. Centralize the mapping or use polymorphism.
- **Shotgun Surgery**: one logical change requires scattered edits. Gather co-changing behavior into one module.
- **Divergent Change**: one module changes for unrelated reasons. Separate responsibilities.
- **Speculative Generality**: abstractions or hooks serve no current requirement. Remove or inline them.
- **Message Chains**: callers navigate long object chains. Hide traversal behind an appropriate method.
- **Middle Man**: a type or function mostly delegates. Call the real target directly.
- **Refused Bequest**: a subtype ignores most inherited behavior. Prefer composition.

## 4. Run independent reviews

Give both reviewers the exact commands, commit list, worktree summary, and untracked-file contents that form the review corpus.

Ask the Standards reviewer to report, per file or hunk, every documented-rule violation with the source file and rule, plus possible baseline smells by name and quoted hunk. It must distinguish hard violations from heuristics, respect repository overrides, skip tool-enforced rules, and stay under 400 words.

Ask the Spec reviewer to report missing or partial requirements, unrequested behavior or scope creep, and requirements that appear implemented incorrectly. It must quote the relevant spec line for each finding and stay under 400 words.

## 5. Aggregate

Present the reports under `## Standards` and `## Spec`, verbatim or lightly cleaned. Do not merge or rerank across axes. End with one line giving the finding count and worst issue within each axis; do not choose a single overall winner.
