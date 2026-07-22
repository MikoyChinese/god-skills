# Issue Tracker: Local Markdown

Issues and specs for this repository live as Markdown under `.scratch/`.

## Conventions

- Use one directory per feature: `.scratch/<feature-slug>/`.
- Store its spec at `.scratch/<feature-slug>/spec.md`.
- Store one implementation task per file at `.scratch/<feature-slug>/tasks/<NN>-<slug>.md`, numbered from `01` in dependency order.
- Record workflow state in a `Status:` line near the top.
- Append discussion under a `## Comments` heading.
- Record dependencies in a `Blocked by: NN, NN` line. A task is unblocked when every listed file has a completed status.

When a skill says to publish to the tracker, create the appropriate file under `.scratch/<feature-slug>/`, creating directories as needed. When it says to fetch a task, read the referenced file in full.
