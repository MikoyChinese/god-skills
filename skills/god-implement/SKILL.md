---
name: god-implement
description: Implement work described by a spec or task using behavior-focused red-green slices, regular verification, and a final God Review. Use when a concrete piece of work is ready to build.
---

# God Implement

Implement the work described by the user, spec, or task. Read the applicable domain glossary and ADRs first. If the request points to a tracker item, fetch its full body and comments using `docs/agents/issue-tracker.md`. If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` is missing, use `$god-help` to initialize the project first. If the current agent cannot invoke `$god-help`, stop and tell the user to run `$god-help` explicitly and request initialization, then rerun `$god-implement`.

## Test-driven implementation

Use red -> green development where practical at pre-agreed public seams:

1. Before writing tests, identify the public interfaces where behavior can be observed and confirm those seams with the user unless they were already approved in the spec.
2. Write one failing test for one behavior.
3. Confirm it fails for the expected reason.
4. Write only enough implementation to pass it; do not anticipate future tests or add speculative behavior.
5. Run that focused test, then repeat with the next vertical behavior slice.

Tests must describe externally observable behavior through public interfaces and survive internal refactors. Expected values must come from an independent source such as the spec, a known literal, or a worked example.

Avoid tests coupled to private methods, internal call counts, internal collaborators, or database inspection that bypasses the public interface. Mock only genuine system boundaries such as external APIs, time/randomness, and occasionally databases or filesystems; prefer a real test database where practical. Inject boundary dependencies and expose operation-specific interfaces rather than a generic conditional fetcher.

Do not write all tests and then all implementation. Each red-green cycle must be a narrow, complete tracer bullet. Defer broader refactoring to review unless a small cleanup is necessary to continue safely.

## Verification and completion

- Run type checking regularly.
- Run the affected test file or smallest relevant test target regularly.
- Run the full test suite once at the end.
- Use `$god-review` against the agreed fixed point when implementation is complete.
- Commit only when the user, owning spec, or applicable repository instructions explicitly require it. Otherwise leave the reviewed changes uncommitted and report their state.
- Before committing, inspect `git status --short`, stage only the in-scope changes produced for this task, then inspect both `git diff --cached --name-only` and `git diff --cached`. Commit only after confirming that every staged file and hunk belongs to the requested work and that unrelated user changes remain unstaged.
