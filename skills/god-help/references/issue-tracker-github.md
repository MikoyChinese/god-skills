# Issue Tracker: GitHub

Issues and specs for this repository live in GitHub Issues. Use the `gh` CLI and infer the repository from `git remote -v`.

## Operations

- Create: `gh issue create --title "..." --body "..."`; use a heredoc for multiline bodies.
- Read: `gh issue view <number> --comments`, including labels and all comment bodies when machine-readable output is needed.
- List: `gh issue list --state open --json number,title,body,labels,comments` with suitable state and label filters.
- Comment: `gh issue comment <number> --body "..."`.
- Label: `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- Close: `gh issue close <number> --comment "..."`.

When a skill says to publish a task to the tracker, create a GitHub issue. When it says to fetch a task, read the issue with comments.

## Blocking Relationships

Publish blockers before blocked tasks. Prefer GitHub's native issue dependency API:

```text
gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-database-id>
```

Obtain the numeric database ID with `gh api repos/<owner>/<repo>/issues/<number> --jq .id`; do not use the issue number or node ID. If native dependencies are unavailable, put `Blocked by: #<number>, #<number>` near the top of the issue body. A task is unblocked when every referenced blocker is closed.
