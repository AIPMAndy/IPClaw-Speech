# IPClaw 口播版

> 🎙️ **IPClaw 生态的口播内容创作工具** - AI 驱动的口播选题与文案工作台

纯静态前端：AI 口播选题与文案工作台。数据存 **Supabase**，生成 / 对话 / 爆款分析走 **DeepSeek**，可部署在 **Netlify** 等静态托管，无需自建 Node 后端。

<!-- andy-geo:start -->
## 一句话简介

**IPClaw 生态的 AI 口播助手 - 选题生成与文案创作工具**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/IPClaw-Speech)
- 联系：微信 `AIPMAndy`（备注「IPClaw-Speech」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**IPClaw 口播版：IPClaw 生态的 AI 口播助手 - 选题生成与文案创作工具

**包含什么？**主要模块：产品定位、功能概览、技术栈、目录结构、快速开始、本地开发。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

---

## 🎯 产品定位

**IPClaw 口播版** 是 [IPClaw 生态](https://github.com/AIPMAndy/IPClaw-for-Seniors) 的垂直工具，专为内容创作者打造：

- 🎙️ **口播创作者** - 短视频、播客、直播
- ✍️ **自媒体人** - 公众号、知乎、小红书
- 👴 **50+ 长辈** - 配合 IPClaw for Seniors 使用

---

## ✨ 功能概览

- **AI 对话**：Agent 批量生成口播包、Ask 答疑；侧栏 **爆款参考** 按关键词拉选题与标题并可注入对话
- **选题库**：分页、筛选、行内编辑，数据直连 Supabase
- **生成偏好**：人设与语气等设置，存 `app_settings`

---

## 🏗️ 技术栈

| 部分 | 说明 |
|------|------|
| 页面 | `index.html` + `app.js` + `styles.css` |
| 数据库 | Supabase（PostgreSQL），见 `supabase/schema.sql` |
| AI | DeepSeek Chat Completions API（浏览器 `fetch`） |
| 部署 | Netlify；构建时用 `scripts/netlify-inject.mjs` 注入密钥 |

---

## 📁 目录结构

```
├── index.html              # 入口（NETLIFY_CONFIG 占位，构建时被替换）
├── app.js                  # 业务逻辑
├── styles.css              # 样式
├── netlify.toml            # 发布目录与构建命令
├── package.json            # npm run inject
├── scripts/
│   └── netlify-inject.mjs  # 构建：把环境变量写入 index.html
└── supabase/
    └── schema.sql          # 建表与 RLS（需在控制台执行）
```

---

## 🚀 快速开始

### 1. Supabase 准备

1. 新建项目，打开 **SQL Editor**。
2. 执行仓库中的 `supabase/schema.sql`（创建 `topics`、`app_settings`、`generation_logs` 等）。
3. 在 **Project Settings → API** 获取：
   - **Project URL**（形如 `https://xxx.supabase.co`，不要带 `/rest/v1`）
   - **anon public** 或 **publishable** 密钥
4. 按业务收紧 **RLS**；浏览器会使用 anon 密钥访问数据库。

### 2. Netlify 部署

1. 将仓库连接到 Netlify，使用默认分支构建。
2. 在 **Site configuration → Environment variables** 添加（Production / Preview 按需勾选）：

   | 变量 | 说明 |
   |------|------|
   | `DEEPSEEK_API_KEY` | DeepSeek API Key（**必填**，缺则构建失败） |
   | `SUPABASE_URL` | Supabase 项目 URL |
   | `SUPABASE_ANON_KEY` | anon 公钥；也可使用 `SUPABASE_PUBLISHABLE_KEY` |

3. `netlify.toml` 已配置：

   ```toml
   [build]
     publish = "."
     command = "node scripts/netlify-inject.mjs"
   ```

4. 触发部署。构建成功后，页面内的 `window.__speakSupabase` 与 `window.__DEEPSEEK_API_KEY` 由注入脚本写入。

**注意：** 不要将「已注入真实密钥」的 `index.html` 提交到 Git；仓库中应始终保持占位空串。

---

## 💻 本地开发

需要 **Node.js**（用于注入脚本）。

1. 复制环境变量（勿提交）：

   ```bash
   # 在项目根创建 .env（已被 .gitignore 忽略），例如：
   # DEEPSEEK_API_KEY=sk-...
   # SUPABASE_URL=https://xxx.supabase.co
   # SUPABASE_ANON_KEY=eyJ... 或 sb_publishable_...
   ```

2. 生成带密钥的 `index.html`（可选，用于本地联调）：

   ```bash
   npm run inject
   ```

3. 用静态服务器打开站点（避免 `file://` 带来的限制）：

   ```bash
   npx serve .
   ```

若未配置完整变量，注入脚本会告警，页面可能以「离线示例」运行 DeepSeek 相关能力。

---

## 🔒 安全说明

- 部署后的 HTML **可见** Supabase anon 与 DeepSeek Key，访客可在开发者工具中看到；这是静态站「全员共用一把钥匙」模式的固有风险。
- 务必配置 **RLS**、监控 **DeepSeek 用量与费用**；更高安全需 **服务端或 Edge 函数** 代理 AI 与敏感操作。

---

## 🛠️ 脚本说明

- `npm run inject`：等价于 `node scripts/netlify-inject.mjs`，读取 `process.env` 与可选的 `.env`，替换 `index.html` 中 `<!-- NETLIFY_CONFIG_START -->` … `<!-- NETLIFY_CONFIG_END -->` 整块；并对全文中 `DEEPSEEK_API_KEY_PLACEHOLDER` 做全局替换（若存在）。

---

## 🌟 IPClaw 生态

**IPClaw 口播版** 是 IPClaw 生态的一部分：

- 🖥️ [**IPClaw for Seniors**](https://github.com/AIPMAndy/IPClaw-for-Seniors) - 让 50+ 长辈也能做自己的 IP
- 🎙️ **IPClaw 口播版** - AI 口播选题与文案工具（本项目）
- 🌐 [**MDskill-Web**](https://github.com/AIPMAndy/MDskill-Web) - Markdown 在线排版工具

---

## 📮 联系方式

- 💬 微信：AIPMAndy
- 🐛 Bug 反馈：[GitHub Issues](https://github.com/AIPMAndy/IPClaw-Speech/issues)
- 💡 功能建议：[GitHub Issues](https://github.com/AIPMAndy/IPClaw-Speech/issues)

---

## 📄 开源协议

本项目基于原项目 [ai-speech](https://github.com/Jaller-coder/ai-speech) 修改，感谢原作者！

MIT License

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「IPClaw-Speech」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->
