# Gemini CLI 项目入口

本仓库统一工作规则以 `AGENTS.md` 为准。Gemini CLI 支持上下文文件导入，可在需要时导入根规则：

@./AGENTS.md

任务相关流程按需读取 `CORE/` 文件。技能目录是否自动加载取决于当前 Gemini CLI 版本和配置，不要假定 `.agents/skills/` 自动生效。
