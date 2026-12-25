# 登记过的 Skill 为什么在 Codex 新会话里用不了？

作者：AI_Panda｜2026-12-25

**先说结论：** 技能清单能帮助 AI 按任务找到候选能力，但登记一个 Skill、当前会话能调用、获准执行、实际完成验证是四件不同的事。不要把文件存在或同名插件当成已经能用。

### 1. 建一份按任务索引的清单

使用 AI_Panda 工作台时，把 `skills/registry.md` 复制为 `skills/registry.local.md`，在个人副本里登记技能。已有清单就沿用，不需要重建。每行写清用途关键词、来源与版本、入口、使用限制，以及最近一次验证的证据。个人表不要公开上传，凭据和客户资料不要写入。

### 2. 先看有没有，再看为什么没被选中

工作台登记表只是索引，不是 Codex 实际发现的技能列表。以 Codex CLI 或 IDE 扩展为例：先确认当前项目，打开 `/skills` 或输入 `$` 查看候选，不必选中或运行。

- 如果候选里没有：核对当前工作目录及其到仓库根目录之间的 `.agents/skills`、用户主目录的 `.agents/skills` 等实际技能位置；确认技能文件夹中有包含 `name` 和 `description` 的 `SKILL.md`。也要核对技能是否已被禁用。不是把名字填进登记表就会出现在 Codex 里。
- 如果候选里有，但普通任务描述没有选中它：这是选择问题，不等于未安装。OpenAI 文档说明，Codex CLI 从 0.176.0 起默认初始技能列表仅提供名称和位置，不再包含描述。若匹配词只写在描述里，可在另一次获准的安全测试中显式指定目标技能。

以上第一步只是发现性检查，不等于技能运行成功，也不推断其他 ChatGPT 客户端或你自己的版本都采用相同机制。

### 3. 同名不代表同一个工具

假设有两条名为 total-check 的虚构登记：

- 团队工具 v1：检查表格合计；上次样例通过，但本次会话尚未确认入口。
- 编辑器插件 v2：检查文档摘要；只允许手动操作，未完成样例验证。

如果任务是核对电子表格，不要只按名称选择。先核对第一条的真实入口与当前权限；不可用就说明缺口，必要时手算。第二条即使同名，也不能据此替换第一条或绕过手动限制。

### 4. 用一句提示词，验证 AI 是否理解

> 我要检查五个项目的合计。先查技能表里相关用途，不安装、不调用。分别告诉我候选的来源与上次证据、本次会话是否有入口、使用限制、缺少什么授权。如果没有可用技能，就给出不依赖它的检查办法。

这只是虚构验收示例，并非跨智能体实测。真正的“样例通过”应对应指定版本与环境、实际任务的结果和证据；升级、换环境、权限或来源后重新核验，而不是沿用旧通过记录。

参考：
- [AI_Panda 工作台](https://github.com/AIPanda0222/ai-workbench)
- [技能登记指南](https://github.com/AIPanda0222/ai-workbench/blob/main/starter/skills/README.md)
- [空白登记模板](https://github.com/AIPanda0222/ai-workbench/blob/main/starter/skills/registry.md)
- [按任务查找技能的提示词](https://github.com/AIPanda0222/ai-workbench/blob/main/starter/skills/prompts.md)
- [OpenAI 官方：技能使用、发现路径及 CLI 版本变化](https://learn.chatgpt.com/docs/build-skills)
- [Codex CLI 0.176.0 更新记录](https://github.com/openai/codex/releases/tag/rust-v0.176.0)
