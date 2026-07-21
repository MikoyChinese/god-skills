# Install God Skills

[English](#english) | [简体中文](#简体中文)

## English

An agent must ask the user to choose the installation scope before changing files:

> Do you want these skills installed for your user account or only for the current project?

Do not infer the scope. Explain the impact:

| Scope | Destination | Effect |
| --- | --- | --- |
| User | `$HOME/.agents/skills` | Available across all projects for the current user |
| Project | `<project-root>/.agents/skills` | Available only in that repository and shareable through version control |

Before copying, check for existing destination skills. Preserve existing versions unless the user explicitly approves replacement or update. Copy each complete skill directory, including `SKILL.md`, `agents/`, and `references/`.

Use a temporary source checkout so installation does not leave a cloned repository in the user's working directory. Keep these variables in the same shell session as the copy commands:

```bash
god_skills_tmp="$(mktemp -d)"
git clone --depth 1 https://github.com/MikoyChinese/god-skills.git "$god_skills_tmp/repo"
god_skills_source="$god_skills_tmp/repo/skills"
```

### User-level installation

Use this when the user wants the skills in every project:

```bash
mkdir -p "$HOME/.agents/skills"
cp -R "$god_skills_source"/* "$HOME/.agents/skills/"
```

State that this changes the user's global Codex environment before writing outside the current project.

### Project-level installation

Run this from the target project's root when the skills should apply only to that repository:

```bash
mkdir -p .agents/skills
cp -R "$god_skills_source"/* .agents/skills/
```

Review and commit `.agents/skills` when the team should receive the same skills.

### Install selected skills

The same scope rules apply to a partial installation. For example:

```bash
# User level
cp -R "$god_skills_source"/god-help "$god_skills_source"/god-spec "$god_skills_source"/god-review "$HOME/.agents/skills/"

# Project level, run from the target project's root
cp -R "$god_skills_source"/god-help .agents/skills/
```

After checking that the destination contains the expected skill directories, remove only the temporary checkout:

```bash
rm -rf -- "$god_skills_tmp"
unset god_skills_tmp god_skills_source
```

Start a new Codex session after installation so Codex can discover the skills. If copying fails, do not claim success; clean up the exact temporary directory and report the failure.

## 简体中文

agent 修改文件前，必须先询问用户选择安装范围：

> 你希望将这些技能安装到用户级，还是仅安装到当前项目？

不得擅自推断范围。应先说明影响：

| 范围 | 目标目录 | 影响 |
| --- | --- | --- |
| 用户级 | `$HOME/.agents/skills` | 当前用户的所有项目都可以使用 |
| 项目级 | `<项目根目录>/.agents/skills` | 仅该仓库可用，并可通过版本控制与团队共享 |

复制前检查目标位置是否已有同名技能。除非用户明确同意替换或更新，否则保留现有版本。必须复制完整的技能目录，包括 `SKILL.md`、`agents/` 和 `references/`。

使用临时检出目录作为安装源，避免安装后在用户工作目录中留下克隆仓库。以下变量和复制命令必须在同一个 shell 会话中使用：

```bash
god_skills_tmp="$(mktemp -d)"
git clone --depth 1 https://github.com/MikoyChinese/god-skills.git "$god_skills_tmp/repo"
god_skills_source="$god_skills_tmp/repo/skills"
```

### 用户级安装

当用户希望在所有项目中使用这些技能时：

```bash
mkdir -p "$HOME/.agents/skills"
cp -R "$god_skills_source"/* "$HOME/.agents/skills/"
```

写入当前项目之外的位置前，应明确说明这会改变用户的全局 Codex 环境。

### 项目级安装

当技能仅适用于某个仓库时，在目标项目根目录执行：

```bash
mkdir -p .agents/skills
cp -R "$god_skills_source"/* .agents/skills/
```

如果团队成员也应使用相同技能，请检查并提交 `.agents/skills`。

### 安装指定技能

只安装部分技能时，同样遵循上述范围规则。例如：

```bash
# 用户级
cp -R "$god_skills_source"/god-help "$god_skills_source"/god-spec "$god_skills_source"/god-review "$HOME/.agents/skills/"

# 项目级：在目标项目的根目录执行
cp -R "$god_skills_source"/god-help .agents/skills/
```

确认目标目录包含预期的技能后，只删除本次安装创建的临时检出目录：

```bash
rm -rf -- "$god_skills_tmp"
unset god_skills_tmp god_skills_source
```

安装完成后启动新的 Codex 会话，让 Codex 发现这些技能。如果复制失败，不要声称安装成功；应清理本次创建的确切临时目录，并报告失败情况。
