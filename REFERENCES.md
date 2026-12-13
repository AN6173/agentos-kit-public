# 官方资料与兼容性核对

本包的目录设计与安装说明根据以下官方资料核对，日期为 2026-12-07。各平台可能更新加载规则，正式部署前请再次核对目标版本。

## OpenAI / ChatGPT / Codex

- ChatGPT 自定义指令与字符限制：<https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions>
- ChatGPT Projects、项目指令、资料上传和各方案文件数限制：<https://help.openai.com/en/articles/10169521-projects-in-chatgpt>
- Codex 的 AGENTS.md 发现顺序与全局/项目规则：<https://learn.chatgpt.com/docs/agent-configuration/agents-md>
- ChatGPT / Codex Skills 结构和加载方式：<https://learn.chatgpt.com/docs/build-skills>
- Codex 自定义配置总览：<https://learn.chatgpt.com/docs/customization/overview>

## Anthropic / Claude Code

- Claude Code 工作机制、工具、CLAUDE.md、AGENTS.md：<https://code.claude.com/docs/en/how-claude-code-works>
- Skills、Hooks、Subagents 的使用边界：<https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more>
- Claude Code 设置和权限：<https://code.claude.com/docs/en/settings>

## Google / Gemini CLI

- GEMINI.md 上下文文件、层级和导入：<https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md>

## GitHub Copilot / VS Code

- Copilot 自定义指令：<https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions>
- VS Code Agent 自定义指令文件格式：<https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference>

## Cursor

- Cursor Rules 文档入口（请按所装版本核对）：<https://docs.cursor.com/context/rules>

## 关键兼容性说明

- `AGENTS.md` 是跨 Agent 规则文件格式，但各 Agent 的发现路径、层级和优先级不同；文件存在不代表每个平台自动加载。
- Codex 默认使用 `AGENTS.md`；其全局目录通常是 `~/.codex/AGENTS.md`，项目规则在仓库内按目录层级发现。
- Claude Code 使用 `CLAUDE.md`，并能读取仓库中的 `AGENTS.md` 作为替代入口；本包提供显式 `CLAUDE.md` 适配文件以便检查。
- Gemini CLI 默认使用 `GEMINI.md`，支持 `@./AGENTS.md` 导入；也可在其配置中修改上下文文件名。
- GitHub Copilot 支持 `.github/copilot-instructions.md` 和 `AGENTS.md`；路径级规则另有专用格式。
- Cursor 的规则采用 `.cursor/rules/*.mdc`；不同版本、模式对 `AGENTS.md` 的发现支持可能不同，因此本包提供 `.mdc` 适配入口。
- Skills 目录不是所有平台通用自动发现路径。Agent Skills 的 `SKILL.md` 格式可以复用，但必须安装到目标运行时支持的目录。
- MCP 是外部工具/数据连接协议，不是提示词，也不会自动授权。Hooks 是运行时机制，具体事件、配置格式和退出行为依平台而异。
- ChatGPT 普通聊天不会自动读取你电脑本地的 AgentOS 目录；需要粘贴自定义指令、在 Project 中配置指令并上传资料，或使用账户实际支持的 Skills/Apps。
