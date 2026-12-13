# ZCode Agent 配置指南

适用对象：Z.ai 的 ZCode Agent（zcode.z.ai），不是其他同名产品。

## 1. 配置映射

| AgentOS 文件 | ZCode 位置 | 用途 |
|---|---|---|
| `GLOBAL/USER_RULES.md` | `~/.zcode/AGENTS.md` | 所有项目共享的个人工作偏好 |
| `AGENTS.md` | 当前 Workspace 根目录 `AGENTS.md` | 完整通用执行规则，项目级入口 |
| `.agents/skills/*/SKILL.md` | 当前 Workspace 的 `.agents/skills/` | 当前项目可调用的四个技能 |
| `.agents/skills/*/SKILL.md`（复制到用户技能目录） | `~/.zcode/skills/<skill-name>/SKILL.md` | 所有项目共享技能 |
| `CORE/*.md` | 与项目根目录的 `AGENTS.md` 保持相对路径 | 详细工作流程，供 Agent 按需读取 |

ZCode 读取用户全局 `~/.zcode/AGENTS.md` 和 Workspace 根目录 `AGENTS.md`，先全局后项目。ZCode 不会扫描子目录中的 `AGENTS.md`，也不展开 `@import`。ZCode 同时兼容项目级 `.agents/skills`。

## 2. Windows 安装

先解压整个 AgentOS 压缩包。以下命令假设解压后的文件夹名为 `AgentOS_Universal_Kit_v1.0`，并且 PowerShell 当前目录位于该文件夹的上一级目录。

### 2.1 安装全局规则

先检查是否已有全局规则：

```powershell
$src = ".\AgentOS_Universal_Kit_v1.0\GLOBAL\USER_RULES.md"
$dstDir = Join-Path $env:USERPROFILE ".zcode"
$dst = Join-Path $dstDir "AGENTS.md"
New-Item -ItemType Directory -Force -Path $dstDir | Out-Null

if (Test-Path $dst) {
    $backup = "$dst.backup.$(Get-Date -Format 'yyyyMMdd-HHmmss')"
    Copy-Item $dst $backup
    Write-Host "Existing global instructions backed up to: $backup"
    Write-Warning "已有 AGENTS.md。请先比较新旧内容，合并后再替换；不要直接覆盖。"
} else {
    Copy-Item $src $dst
    Write-Host "Installed: $dst"
}
```

如果原来不存在全局规则，上述命令会安装。若已存在，则只备份并提示比较，不会自动覆盖。

### 2.2 安装到一个项目

把以下内容复制到项目根目录：

- `AGENTS.md`
- `CORE/` 整个目录
- `.agents/skills/` 整个目录

不要只复制 `AGENTS.md` 而遗漏 `CORE/`；主规则会引用其中的详细流程。

如果项目根目录已经有 `AGENTS.md`、`CORE/` 或 `.agents/skills/`，先备份并合并，不要覆盖现有项目规则或技能。

### 2.3 安装为所有项目共享的技能（可选）

如果希望四个技能在全部 ZCode Workspace 中可用，可将 `.agents/skills` 内四个技能目录分别复制到：

```text
%USERPROFILE%\.zcode\skills\
```

每个技能必须保持以下结构：

```text
.zcode\skills\problem-triage\SKILL.md
.zcode\skills\web-research\SKILL.md
.zcode\skills\safe-change\SKILL.md
.zcode\skills\post-task-review\SKILL.md
```

技能也可以只留在项目的 `.agents/skills/`，无需重复复制。

## 3. ZCode 界面设置

### 3.1 检查规约是否加载

1. 完全重启 ZCode，或在当前任务输入 `/reload`。
2. 新建一个 Workspace 任务。
3. 让 Agent 检查用户级和工作区级 `AGENTS.md` 的实际加载情况。
4. 不能仅凭文件存在就认为规则已经生效。

### 3.2 启用 Skills

打开 `Settings → Skills`：

1. 切换到当前 Workspace 范围。
2. 点击刷新。
3. 检查四个技能是否都出现。
4. 启用需要的技能。
5. 查看每个技能是否识别到 `name`、`description` 和 `SKILL.md`。

ZCode 可根据技能描述自动选择技能；也可在聊天输入 `$problem-triage` 等方式手动调用。不要启用过多无关技能，以免技能描述被压缩，降低自动匹配准确率。

### 3.3 执行模式

常规开发推荐 `Autonomous`（自主模式）：普通低风险修改可连续执行，遇到风险操作时再询问。

不建议为了追求自动化而默认使用 `Full Access`（完全访问）。高风险操作仍应由权限和确认机制控制。

复杂架构设计、疑难问题可打开 Plan Mode；先审阅计划，再允许执行。

### 3.4 Workspace Memory

在 `Settings → General → Memory`（不同版本可能显示为 Settings → Memory）检查 Workspace Memory。

这是可选项。它帮助 ZCode 在同一项目的新任务中携带可复用事实，但会增加 Token 使用。长期规则仍应写进 `AGENTS.md`，不要依赖自动记忆替代正式规约。

## 4. MCP、Subagents 和 Hooks

### MCP

在 `Settings → MCP` 中按实际需要连接工具。只启用可信来源、完成任务所必需的 MCP 服务。不要把“连接成功”视为权限审查完成。

### Subagents

复杂任务可以使用只读 Explore 做代码和资料调查，再由主 Agent 实施修改。自定义子 Agent 时，限制允许使用的工具，并启用 `Inject AGENTS.md`，使其接收全局和项目规则。

### Hooks

本包的 `AUTOMATION/AUTOMATION_GUIDE.md` 是机制设计指南，不是已经安装的 Hook，也不会自行运行。

需要真正拦截操作时，在 `Settings → Hooks` 逐项创建并测试。Hook 会在本机执行命令，部分情况下可在沙盒外运行；先审查命令和脚本，不要直接导入来源不明的 Hook。优先从只读检查、格式检查、测试结果核对开始，再考虑阻止危险写入。

## 5. 验收测试

新建 ZCode 任务，发送：

```text
请检查当前 AgentOS 配置是否真正生效。不要修改任何文件。

1. 报告实际加载的全局 AGENTS.md 和 Workspace AGENTS.md 路径。
2. 列出当前识别到的四个 AgentOS Skills 及其启用状态。
3. 说明遇到疑难问题时采用的故障排查步骤。
4. 说明哪些操作必须先取得我的明确确认。
5. 说明当前可用的工具、MCP 和 Subagents；无法确认的标记为未知。
6. 指出 CORE 文件是否存在，以及是否需要按任务按需读取。

只检查，不修改配置、文件或权限。
```

检查结果与预期不符时，先检查路径、技能启用状态和当前会话是否已 `/reload`，不要直接扩大权限。

## 6. 官方文档

- Agent 指令文件：https://zcode.z.ai/cn/docs/agents
- Skills：https://zcode.z.ai/cn/docs/skill
- Hooks：https://zcode.z.ai/cn/docs/hooks
- Subagents：https://zcode.z.ai/en/docs/subagents
- Commands：https://zcode.z.ai/en/docs/commands

## 7. 重要边界

- 不覆盖已有个人或项目指令；先备份、比较、合并。
- 不把 API Key、密码、Token 放进 `AGENTS.md`、Skill、普通日志或 Git。
- 不启用未经审查的 Hook 或 MCP 服务。
- 不把 Workspace Memory 当作正式知识库或安全存储。
- `AGENTS.md` 是行为指令，不能替代工具授权、沙盒、权限审批和自动化测试。
