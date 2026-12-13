# ChatGPT 安装步骤

1. 打开 **Settings → Personalization → Custom instructions**，启用自定义指令。
2. 将 `CUSTOM_INSTRUCTIONS_FREE_1500.md` 全文复制到自定义指令。Free/Go 当前上限为 1,500 字符；Plus、Pro、Business、Enterprise、Education 当前上限为 5,000 字符。以官方页面和账户实际显示为准。
3. 创建一个 ChatGPT Project，在项目设置的 Instructions 中粘贴 `PROJECT_INSTRUCTIONS.md`。
4. 将 `AGENTS.md` 和 `PROJECT_KNOWLEDGE.md` 上传到该 Project，作为参考资料。Free 用户当前每个 Project 最多上传 5 个文件；这两份已覆盖通用规则和关键工作流程。普通聊天不会自动访问你电脑中的 AgentOS 文件夹。
5. 如果使用 ChatGPT Work / Skills，按当前账户支持的 Skills 安装方式单独安装 `SKILL.md`。不要假设上传文件后 Skill 就会自动注册。
6. 在 Project 中执行 README 中的“规则加载检查”提示，确认项目指令和文件确实可用。

## ChatGPT 的边界

- 自定义指令是全局行为偏好，不是操作系统级安全控制。
- 项目 Instructions 定义项目范围内的行为，知识文件提供参考资料。
- Web Search、数据分析、应用连接器等能力必须在当前产品界面可用；提示词不能凭空增加工具或访问权限。
- 对高风险操作仍应采用产品自身的确认和权限机制。
