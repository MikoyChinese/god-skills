# God Skills

**English** | [简体中文](README.zh-CN.md)

God Skills is a focused software-delivery workflow for coding agents.

## Upstream reference

This project is based on and adapted from [mattpocock/skills](https://github.com/mattpocock/skills).

## Install

Paste this into your agent's chat:

```text
Install all skills from https://github.com/MikoyChinese/god-skills using your own built-in capabilities without asking me to install tools or run commands. Before changing files, explain and ask me to choose user-level installation (available in all my projects) or project-level installation (available only in the current project and shareable through version control), wait for my answer, then install every skill into your agent's native directory and verify the result.
```

## Workflow

```text
$god-grilling -> $god-spec -> $god-tasks -> $god-implement -> $god-review
```

Use `$god-help` to choose the correct entry point or initialize a repository's issue-tracker and domain-document conventions.

Keep `$god-grilling`, `$god-spec`, and `$god-tasks` in one context. Implement each unblocked task in a fresh context.

Use `$god-handoff` independently when the current discussion or task should continue in one fresh subagent; it is not a required delivery phase.

## Skills

| Skill | Purpose |
| --- | --- |
| `$god-help` | Route work and initialize project conventions |
| `$god-grilling` | Sharpen an idea and record domain language and decisions |
| `$god-spec` | Synthesize and publish the current discussion as a spec |
| `$god-tasks` | Publish dependency-aware tracer-bullet tasks |
| `$god-implement` | Build a task with behavior-focused red-green slices |
| `$god-review` | Review standards and spec fidelity as separate axes |
| `$god-handoff` | Transfer the current task to one fresh subagent |

## Repository layout

```text
skills/
  god-grilling/
  god-handoff/
  god-help/
  god-implement/
  god-review/
  god-spec/
  god-tasks/
```

Keep each directory intact when copying it. `SKILL.md`, `agents/`, and `references/` are all part of the skill package.
