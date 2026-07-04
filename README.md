# Codex Workspace OS

用于初始化 Codex 多项目工作区、维护项目记忆，以及创建相互独立的项目子文件夹。

## 安装

需要已安装支持插件功能的 Codex CLI。

```bash
codex plugin marketplace add rayspring2016/codex-workspace-os
codex plugin add codex-workspace-os@codex-workspace-os
```

安装完成后新建一个 Codex 对话，并说：

```text
初始化这个 Codex 工作区
```

## 更新

```bash
codex plugin marketplace upgrade codex-workspace-os
codex plugin add codex-workspace-os@codex-workspace-os
```

更新后请新建对话，使 Codex 加载最新技能。

## 功能

- `begin`：创建或合并工作区 `AGENTS.md`，并初始化 `MEMORY.md`
- `memory-create`：仅在用户明确要求时写入项目记忆
- `memory-delete`：经确认后删除指定项目记忆
- `subfolders`：创建带独立指令和记忆的项目子文件夹

本插件不需要外部服务，也不会自动上传工作区内容。
