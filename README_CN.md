> 本文档为原仓库 [README.md](./README.md) 的中文使用说明（仅新增 `README_CN.md`，未修改原英文 `README.md`，避免后续同步上游产生冲突）。

# prompts.chat（全球最大的开源 AI 提示词库）

> 原名 **Awesome ChatGPT Prompts**，适用于 ChatGPT、Claude、Gemini、Llama、Mistral 等所有主流 AI 助手。

- 官网在线浏览：[prompts.chat/prompts](https://prompts.chat/prompts)
- 直接在 GitHub 查看汇总文本：[PROMPTS.md](./PROMPTS.md) / [prompts.csv](./prompts.csv)
- Hugging Face 数据集：[fka/prompts.chat](https://huggingface.co/datasets/fka/prompts.chat)

---

## 这个项目包含什么？

1. **精选 Prompt 提示词库**
   - 收录海量社区贡献的实用角色与任务提示词，可在官网直接搜索复制，也支持以 Markdown（`PROMPTS.md`）、CSV（`prompts.csv`）或 Hugging Face 数据集格式调用。
   - 想贡献新提示词可在 [prompts.chat/prompts/new](https://prompts.chat/prompts/new) 提交，会自动同步到仓库。
2. **Bots 与 Bot Teams（常驻 AI Agent 目录）**
   - **[Bots](https://prompts.chat/bots)**：发现和分享常驻 AI 助手（如 OpenClaw、Hermes Agent、Grok Bot 等），每页均提供各平台安装说明、运行环境要求（云端 / 本地电脑 / 两者兼可）以及推荐搭配。
   - **[Bot Teams](https://prompts.chat/bots/teams)**：多个 Bot 协同交接工作的团队组合（带交互式协作图），支持一键安装整个团队的 Bot；也提供 JSON API：`GET /api/teams?sort=newest`（支持 `oldest`/`upvotes` 及 `page`/`perPage` 分页）。
3. **免费互动提示词教程（The Interactive Book of Prompting）**
   - 31+ 章互动式提示词工程指南，覆盖基础入门、思维链（CoT）、少样本学习、从 Prompt 到 Skill/Agent/Bot/Team 的演进、Computer Use 与 AI 辅助软件开发，支持 17 种语言。
   - 阅读地址：[Start Reading](https://fka.gumroad.com/l/art-of-chatgpt-prompting)（源码在 [`src/content/book`](./src/content/book)）
4. **儿童 AI 启蒙冒险（Prompting for Kids）**
   - 面向 8–14 岁青少年的游戏化互动学习站：[prompts.chat/kids](https://prompts.chat/kids)

---

## 日常使用与集成方式（无需克隆整仓）

### 1. 网页直接使用（最简单）
直接打开 [prompts.chat/prompts](https://prompts.chat/prompts) 搜索需要的场景提示词，一键复制到 ChatGPT / Claude / Gemini 等工具中即可。

### 2. 命令行（CLI）使用
```bash
npx prompts.chat
```

### 3. Claude Code 插件
在 Claude Code 中执行：
```text
/plugin marketplace add f/prompts.chat
/plugin install prompts.chat@prompts.chat
```
更多细节见 [CLAUDE-PLUGIN.md](./CLAUDE-PLUGIN.md)。

### 4. 作为 MCP Server 接入 AI 工具
可将 `prompts.chat` 作为 MCP Server 接入支持 MCP 的客户端，提供的工具覆盖提示词、技能、Bots（`search_bots`、`get_bot`、`save_bot`、`list_my_bots`、`get_my_bot`）以及 Bot Teams（`list_teams`、`get_team`、`save_team`）。

- **远程模式（推荐，零本地依赖）**：
  ```json
  {
    "mcpServers": {
      "prompts.chat": {
        "url": "https://prompts.chat/api/mcp"
      }
    }
  }
  ```
- **本地运行模式**：
  ```json
  {
    "mcpServers": {
      "prompts.chat": {
        "command": "npx",
        "args": ["-y", "prompts.chat", "mcp"]
      }
    }
  }
  ```

详见 [MCP API 文档](https://prompts.chat/docs/api)。

---

## 私有化自托管（Self-Hosting）

如果你想为团队搭建一套完全隐私、支持自定义品牌/主题和登录认证（GitHub / Google / Azure AD）的内部提示词库：

**快速初始化（推荐）**：
```bash
npx prompts.chat new my-prompt-library
cd my-prompt-library
```

**手动克隆部署**：
```bash
git clone https://github.com/f/prompts.chat.git
cd prompts.chat
npm install && npm run setup
```

- **数据库要求**：使用 PostgreSQL（官方托管推荐 Neon）。
- 完整部署与容器指南见：[SELF-HOSTING.md](./SELF-HOSTING.md) 和 [DOCKER.md](./DOCKER.md)。

---

## 开源许可（双重许可）

- **网站源码与原创文档（含 `src/content/book` 教程）**：[MIT License](./LICENSE-MIT)
- **提示词内容与数据（`prompts.csv`、`PROMPTS.md` 及社区提交的提示词）**：[CC0 1.0 公共领域贡献](./LICENSE-CC0)

详情见 [LICENSE](./LICENSE)。
