# Codex Workspace OS

这是从 Claude Cowork 版改造而来的 Codex 工作区基础插件，负责工作区初始化、项目记忆管理和子文件夹创建。

## 主要变化

- `.claude-plugin/plugin.json` 改为 `.codex-plugin/plugin.json`
- `commands/begin.md` 改为 Codex 可发现的 `skills/begin/SKILL.md`
- `CLAUDE.md` 改为 Codex 使用的 `AGENTS.md`
- `AskUserQuestion` 改为普通对话提问
- “Claude 个人偏好”改为在初始化对话中收集，并写入当前工作区的 `AGENTS.md`

## 包含内容

- `begin`：初始化当前工作区，创建 `AGENTS.md` 和 `MEMORY.md`
- `memory-create`：仅在用户明确要求时，把项目笔记写入当前 `MEMORY.md`
- `memory-delete`：经确认后删除指定项目记忆，或清空全部项目记忆
- `subfolders`：创建带独立 `AGENTS.md` 和 `MEMORY.md` 的项目子文件夹

## 使用

安装插件后，在新对话中说“初始化这个 Codex 工作区”，或直接要求记忆、删除记忆、创建项目子文件夹。技能会按自然语言自动匹配。

`MEMORY.md` 是这个插件维护的项目文件，不等同于 Codex 产品内置记忆。
