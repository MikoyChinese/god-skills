# God Skills

[English](README.md) | **简体中文**

God Skills 是一组 Codex 技能，用于推动软件工作从需求澄清一直到验证完成。

每个技能都是一个独立目录，以 `SKILL.md` 作为入口。`agents/openai.yaml` 文件提供展示元数据；对应技能会在需要时加载 `references/` 下的文件。

## 安装

将下面这句话复制到你自己的 agent 对话框中：

```text
请阅读 https://github.com/MikoyChinese/god-skills/blob/main/INSTALL.md，先询问我是要用户级安装还是项目级安装，然后安装全部 God Skills，并清理临时源码目录。
```

## 使用

通过名称显式调用技能：

```text
$god-help
$god-spec
$god-plan
$god-implement
$god-debug
$god-review
$god-handoff
```

在同一个请求中说明任务和期望的结束阶段。例如：

```text
使用 $god-help，将这个功能从需求澄清推进到验证完成。
```

## 技能列表

| 技能 | 用途 |
| --- | --- |
| `$god-help` | 选择与风险匹配的工作流，并将任务引导到正确阶段 |
| `$god-spec` | 澄清行为、边界、决策和验收标准 |
| `$god-plan` | 将已批准的工作拆分为可独立验证的垂直切片 |
| `$god-implement` | 实现一个已批准的切片并进行针对性验证 |
| `$god-debug` | 复现、诊断并修复根因尚未确定的问题 |
| `$god-review` | 根据行为契约、仓库规则和证据审查变更 |
| `$god-handoff` | 使用明确的范围、检查项和停止条件移交或委派工作 |

## 推荐流程

对于明确的局部变更：

```text
$god-help -> $god-implement -> $god-review
```

对于涉及多个行为或模块的功能：

```text
$god-spec -> $god-plan -> $god-implement -> $god-review
```

对于根因未知的故障：

```text
$god-debug -> $god-review
```

不确定应选择哪个流程时，使用 `$god-help`。它会根据变更的影响范围和不确定性，选择快速、标准或高风险流程。

## 仓库结构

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

复制时应保持每个技能目录完整。不要只复制 `SKILL.md`：参考资料和 agent 元数据也是技能包的一部分。
