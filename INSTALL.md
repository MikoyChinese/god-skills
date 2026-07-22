# Install God Skills

[English](#english) | [简体中文](#简体中文)

## English

These instructions are for the agent performing the installation. The user should only need to paste the installation request from the README into an agent chat. Use your own built-in network and filesystem capabilities; do not require the user to install a CLI, run a command, or choose an operating-system-specific procedure.

Before changing any files, ask the user to choose an installation scope and wait for their answer:

- **User level**: the skills will be available in all projects for the current user.
- **Project level**: the skills will be available only in the target project and may be committed to share with the team.

Do not infer the scope. Once the user chooses:

1. Determine the native skill directory for your own agent and the selected scope. For Codex, use `$HOME/.agents/skills` for user level or `<project-root>/.agents/skills` for project level. For another agent, use that agent's documented user-level or project-level skill directory instead.
2. Read `https://github.com/MikoyChinese/god-skills` with your available capabilities and discover every directory under `skills/` that contains a `SKILL.md`. Do not require any particular transport or external tool.
3. Check whether any same-named skill already exists in the destination. Preserve existing files and ask the user whether they should be replaced or updated.
4. Materialize every complete source skill directly in the selected destination, including `SKILL.md`, `agents/`, and `references/`. A temporary source checkout is not part of the required workflow.
5. Verify that every discovered source skill has a matching destination directory and `SKILL.md` before reporting success.

After a successful installation, tell the user the exact destination and whether their agent needs a new session to discover the skills. If retrieval or writing fails, do not claim success; report the failure and do not overwrite existing skills.

## 简体中文

以下说明供执行安装的 agent 使用。用户只需要把 README 中的安装请求粘贴到 agent 对话框。使用你自身内置的联网和文件能力；不得要求用户安装 CLI、运行命令或选择与操作系统绑定的安装流程。

修改任何文件前，必须先询问用户选择安装范围，并等待用户回答：

- **用户级**：当前用户的所有项目都可以使用这些 skills。
- **项目级**：仅目标项目可用，也可以提交到版本控制与团队共享。

不得擅自推断安装范围。用户选择后：

1. 根据当前 agent 和用户选择的范围确定其原生 skill 目录。Codex 的用户级目录为 `$HOME/.agents/skills`，项目级目录为 `<项目根目录>/.agents/skills`；其他 agent 应使用自身文档规定的用户级或项目级 skill 目录。
2. 使用当前可用能力读取 `https://github.com/MikoyChinese/god-skills`，找出 `skills/` 下每个包含 `SKILL.md` 的目录。不得依赖某一种传输方式或外部工具。
3. 检查目标位置是否已有同名 skill。保留现有文件，并询问用户是否替换或更新。
4. 将每个完整的源 skill 直接写入用户选择的目标目录，包括 `SKILL.md`、`agents/` 和 `references/`。流程不要求创建临时源码仓库。
5. 报告成功前，验证发现的每个源 skill 在目标位置都有对应目录和 `SKILL.md`。

安装成功后，告知用户准确的安装目录，以及当前 agent 是否需要新建会话才能发现这些 skills。如果获取或写入失败，不得声称安装成功；应报告失败，并且不能覆盖已有 skills。
