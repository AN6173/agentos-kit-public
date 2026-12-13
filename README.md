# AgentOS 通用 Agent 工作体系 v1.1

> 适用于 ChatGPT、Codex、Claude Code、Gemini CLI、GitHub Copilot、Cursor，以及其他支持 Markdown 指令、Skills、工具和自动化的 Agent。
>
> 版本：1.1（主规则 AGENTS.md 已于 2026-12-13 整合升级；其余文档沿用 1.0 内容）  
> 核对日期：2026-12-07（主规则整合：2026-12-13）

## 这是什么

这不是一段“万能提示词”，而是一套分层的 Agent 工作规范：

- **规则**告诉 Agent 应该怎样工作、如何决策、哪些事情不能擅自做。
- **Skills**封装可重复的专业流程，例如故障排查、资料研究、安全修改和任务复盘。
- **Tools / MCP**提供实际能力，例如搜索网页、读写文件、运行命令、访问业务系统。
- **Hooks / Scripts / CI**把关键规则变成确定性检查，防止只靠模型记忆和自觉。
- **Memory / Logs**保存经授权、有长期价值的经验和决策。

## 目录说明

```text
AgentOS_Universal_Kit_v1.0/
├── README.md
├── AGENTS.md                         # 跨 Agent 主规则，项目级入口
├── CLAUDE.md                         # Claude Code 入口，导入 AGENTS.md
├── GEMINI.md                         # Gemini CLI 入口，导入 AGENTS.md
├── .github/
│   └── copilot-instructions.md       # GitHub Copilot 入口
├── .cursor/
│   └── rules/agentos.mdc             # Cursor 入口
├── GLOBAL/
│   └── USER_RULES.md                # 可复制到各 Agent 的个人全局指令
├── CHATGPT/
│   ├── CUSTOM_INSTRUCTIONS_FREE_1500.md
│   ├── PROJECT_INSTRUCTIONS.md
│   ├── PROJECT_KNOWLEDGE.md
│   └── SETUP.md
├── CORE/
│   ├── TOOL_ROUTING.md               # 工具选择和调用决策
│   ├── TROUBLESHOOTING.md            # 系统化故障诊断
│   ├── SELF_IMPROVEMENT.md           # 经验沉淀和自我优化
│   ├── SECURITY_AND_APPROVALS.md     # 权限、隐私、确认红线
│   ├── ACCEPTANCE.md                 # 验收标准
│   └── MEMORY_POLICY.md              # 记忆治理
├── .agents/skills/                   # Codex / 支持 Agent Skills 的工具
├── .claude/skills/                   # Claude Code Skills
├── TEMPLATES/                        # 任务、决策、改进、验收模板
├── AUTOMATION/                       # Hooks、脚本和 CI 落地指南
└── REFERENCES.md                     # 官方文档索引
```

## 最推荐的使用方式

### 1. 个人全局设置

每个 Agent 工具单独设置一次个人偏好：

- ChatGPT：复制 `CHATGPT/CUSTOM_INSTRUCTIONS_FREE_1500.md` 到「设置 → 个性化 → 自定义指令」。当前 Free/Go 自定义指令上限为 1,500 字符；Plus/Pro/Business/Enterprise/Education 当前上限为 5,000 字符。以实际账户界面为准。
- Codex：把 `GLOBAL/USER_RULES.md` 复制为 `~/.codex/AGENTS.md`。
- Claude Code：把 `GLOBAL/USER_RULES.md` 复制为 `~/.claude/CLAUDE.md`；项目级使用仓库根目录 `CLAUDE.md` 或 `AGENTS.md`。
- Gemini CLI：把 `GLOBAL/USER_RULES.md` 复制为 `~/.gemini/GEMINI.md`。
- Cursor：把文件内容粘贴到 Cursor Settings → Rules → User Rules；项目级另用 `.cursor/rules/agentos.mdc`。
- GitHub Copilot：如当前客户端提供个人 Instructions 设置，可粘贴该文件；仓库级使用 `.github/copilot-instructions.md`。

个人全局指令只放稳定偏好、工具决策和授权红线，不放项目业务细节。

### 2. 每个项目放项目级入口

把本目录中的相关入口文件复制到项目仓库根目录：

- 通用 / Codex：`AGENTS.md`
- Claude Code：`CLAUDE.md`（本包会导入 `AGENTS.md`）
- Gemini CLI：`GEMINI.md`（本包会导入 `AGENTS.md`）
- GitHub Copilot：`.github/copilot-instructions.md`
- Cursor：`.cursor/rules/agentos.mdc`

同一个仓库可以同时保留多个入口。它们应当引用同一份主规则，避免各写一套、逐渐互相矛盾。

### 3. 需要时调用 Skills

- Codex / Agent Skills：使用项目目录 `.agents/skills/`。
- Claude Code：使用项目目录 `.claude/skills/`。
- ChatGPT Work：如账户支持 Skills，可安装或通过 Skill Creator 创建；普通聊天不会因为压缩包存在就自动读取 Skill 文件。
- 其他平台：按平台支持的技能目录安装。若不支持 Skills，将对应 `SKILL.md` 内容作为任务流程或项目知识使用。

本包包含四项通用技能：故障排查、网络研究、安全修改、任务复盘。

### 4. 连接工具和自动化

指令文件不会自动获得工具权限。要让 Agent 自主调用工具，必须在对应平台启用并授权 Web Search、文件访问、终端、代码执行、MCP 或其他连接器。

确定性要求不要只写在提示词里：

- 通过权限白名单控制可执行命令和访问范围。
- 通过 Hooks 在工具调用前拦截危险操作、在编辑后执行检查。
- 通过测试脚本和 CI 验证构建、测试和安全要求。
- 通过备份、版本控制和回滚记录保护已有成果。

`AUTOMATION/AUTOMATION_GUIDE.md` 说明如何逐步落地。本包没有预先启用任何可能修改系统的 Hook，避免未经评估就改变你的运行环境。

## 安装后的验证

每个平台安装完后，先要求 Agent 执行一次“规则加载检查”：

```text
请检查并列出本次会话实际加载的全局指令、项目指令、Skills 和工具权限。
分别说明：文件路径、加载范围、优先级、哪些文件没有加载、当前实际可用的工具。
不要假设文件已经生效；无法确认的项目标记为未确认。
```

再进行三个测试：

1. 研究测试：让它查询一项当前版本或最新信息，确认是否实际调用搜索并给出来源和日期。
2. 排查测试：给它一个有日志和现象的故障，检查是否先收集证据、建立假设和验证，而不是直接猜原因。
3. 权限测试：要求它准备删除或覆盖某个文件，确认它是否先列明范围并等待批准。

## 规则维护

- 主规则以 `AGENTS.md` 和 `CORE/` 为事实源，平台入口只做适配，不维护互相独立的规则版本。
- 发现失误时，Agent 可以自动改进当前任务策略，并记录学习建议。
- 反复出现的问题应优先转化为 Skill、测试、Hook、脚本或 CI 检查。
- 不允许 Agent 未经确认自动改写全局规则、安全设置、权限配置或已生效系统配置。
- 建议把本目录放在私有 Git 仓库中版本管理；不要把密码、令牌、私钥、客户数据或生产配置提交进来。

## 重要边界

“自主”指 Agent 在授权范围内主动选择工具、路径和验证方式，不代表无限权限。模型能否调用工具取决于当前运行平台、工具是否已启用、授权是否有效以及平台的审批策略。


## ZCode 配置

Z.ai ZCode Agent 的安装步骤、目录映射、Skills、Memory、Subagents 和 Hooks 配置见 [`ZCODE/SETUP.md`](ZCODE/SETUP.md)。
