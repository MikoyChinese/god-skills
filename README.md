# God Skills

**English** | [简体中文](README.zh-CN.md)

God Skills is a collection of Codex skills for taking software work from clarification to verified completion.

Each skill is a self-contained directory with a `SKILL.md` entrypoint. The `agents/openai.yaml` files provide display metadata; files under `references/` are loaded by the corresponding skill when needed.

## Install

Paste this into your agent's chat:

```text
Read https://github.com/MikoyChinese/god-skills/blob/main/INSTALL.md, ask whether I want user-level or project-level installation, then install all God Skills and clean up the temporary source checkout.
```

## Use

Invoke a skill explicitly with its name:

```text
$god-help
$god-spec
$god-plan
$god-implement
$god-debug
$god-review
$god-handoff
```

Include the task and the desired endpoint in the same request. For example:

```text
Use $god-help to take this feature from clarification through verified delivery.
```

## Skills

| Skill | Use it for |
| --- | --- |
| `$god-help` | Choose a risk-scaled workflow and route the task through the right phases |
| `$god-spec` | Clarify behavior, boundaries, decisions, and acceptance criteria |
| `$god-plan` | Split approved work into independently verifiable vertical slices |
| `$god-implement` | Implement one approved slice with targeted verification |
| `$god-debug` | Reproduce, diagnose, and fix an issue whose cause is not yet proven |
| `$god-review` | Review a change against its contract, repository rules, and evidence |
| `$god-handoff` | Transfer or delegate work with scope, checks, and stop conditions |

## Recommended flows

For a clear, local change:

```text
$god-help -> $god-implement -> $god-review
```

For a feature with multiple behaviors or modules:

```text
$god-spec -> $god-plan -> $god-implement -> $god-review
```

For a bug with an unknown root cause:

```text
$god-debug -> $god-review
```

Use `$god-help` when you are unsure which flow fits. It selects a quick, standard, or high-risk lane based on the change's blast radius and uncertainty.

## Repository layout

```text
skills/
  god-debug/
  god-handoff/
  god-help/
  god-implement/
  god-plan/
  god-review/
  god-spec/
```

Keep each skill directory intact when copying it. Do not copy only `SKILL.md`: references and agent metadata are part of the skill package.
