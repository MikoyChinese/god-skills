# God Skills

[English](README.md) | **简体中文**

God Skills 是一套面向 coding agent、聚焦于软件交付的工作流。

## 上游参考

本项目基于并改编自 [mattpocock/skills](https://github.com/mattpocock/skills)。

## 安装

将下面这句话复制到你的 agent 对话框中：

```text
请使用你自身内置的能力安装 https://github.com/MikoyChinese/god-skills 提供的全部 skills，不要让我安装工具或执行命令。修改文件前，先说明区别并询问我选择用户级安装（我的所有项目都可用）还是项目级安装（仅当前项目可用，并可通过版本控制与团队共享）；等待我回答后，将所有 skills 安装到当前 agent 对应范围的原生目录并逐一验证结果。
```

## 工作流

```text
$god-grilling -> $god-spec -> $god-tasks -> $god-implement -> $god-review
```

使用 `$god-help` 选择正确的入口，或初始化仓库的 issue tracker 与领域文档约定。

`$god-grilling`、`$god-spec` 和 `$god-tasks` 应保持在同一个上下文中。每个已解除阻塞的 task 应在新的上下文中实现。

当当前讨论或任务需要交给一个全新的 subagent 继续时，可独立使用 `$god-handoff`；它不是交付流程中的必经阶段。

## 技能列表

| Skill | 用途 |
| --- | --- |
| `$god-help` | 路由工作并初始化项目约定 |
| `$god-grilling` | 通过访谈完善想法并记录领域语言和决策 |
| `$god-spec` | 将当前讨论综合并发布为 spec |
| `$god-tasks` | 发布带依赖关系的 tracer-bullet tasks |
| `$god-implement` | 用面向行为的 red-green 切片实现 task |
| `$god-review` | 分别审查代码规范与 spec 一致性 |
| `$god-handoff` | 将当前任务交给一个全新的 subagent |

## 仓库结构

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

复制时应保持每个目录完整。`SKILL.md`、`agents/` 和 `references/` 都属于技能包。
