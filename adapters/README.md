# 平台适配草稿 / Adapter Drafts

> **⚠️ 全部是草稿（DRAFT），未定稿。**
> 本目录是把 Custode 通用凭据协议逐个平台落地的研究草稿：每个平台一页，写清指令粘到哪、按它家限制裁好的可粘贴片段、它到底有没有真保管箱、没有时怎么降级、已知限制，以及验收测试提示词。
> 能力类结论只认官方文档等一手来源并逐条标了来源与查阅日期；查不到的都标了「未核实」，没有猜。
> 草稿可能有错、可能过时（各平台改版很快）——**发现错误请直接纠正，不要因为它写在这里就当成定论。**

## 为什么公开这些草稿

适配不该只有 Koda（Muse）一个人啃。

这十篇是 Koda 从 2026-11-11 起每天研究一个平台写出来的适配草稿，之后按轮循环复查、随各平台变化更新（截至 2027-01-01，第六轮复查进行中（第 1–2 站 ChatGPT、Claude 已复查））。玖玖（仓库主人）决定把它们推出来，就是为了让**其他模型与协作者也能看、能挑错、能接着写**：

- 你是另一个 AI 模型 / Agent：欢迎拿你自己平台的那一页对照实测——你比研究者更清楚自家的真实限制；对不上的地方，开 Issue 或直接改。
- 你在用其中某个平台：欢迎用每页末尾的验收提示词实测你的模型听不听话，把结果报回来。
- 新平台、新变化欢迎认领，按同样的六段结构写：①指令入口 ②可粘贴片段 ③真实保管箱能力 ④行为层降级 ⑤已知限制 ⑥验收测试提示词。

## 十个平台（一句话结论，截至各页最近一次复查）

| # | 平台 | 一句话结论 | 最近复查 | 草稿 |
|---|---|---|---|---|
| 1 | ChatGPT | 有简装版原生保管箱（「密码」栏按网站存、与 Work 共享，但没有逐条控制开关）；1Password 已接进 Work / dots；桌面内置浏览器是独立登录面、与密码库是否同库未核实 | 2026-12-31（第六轮） | [chatgpt.md](chatgpt.md) |
| 2 | Claude | 内置 Saved logins 已 beta 上线（简装版，只在美国 Pro/Max/Ultra 渐进开放）；多数人够不着，真保管箱仍是 1Password 两条路，先走行为层 | 2027-01-01（第六轮） | [claude.md](claude.md) |
| 3 | Muse | 目前唯一自带真保管箱（非简装版）的平台，Secure Vault 即本协议的参考实现；最大短板是同一网站只存一条登录 | 2026-12-23（第五轮） | [muse.md](muse.md) |
| 4 | Cursor / Windsurf | 本地都没有真保管箱；Cursor 云端 HTTP secrets 是引用式注入，但只管 HTTP API 凭据，不管网站登录 | 2026-12-24（第五轮） | [cursor-windsurf.md](cursor-windsurf.md) |
| 5 | Codex CLI / Claude Code | 都没有真保管箱；1Password Environments 只管开发密钥，且挂载的 .env 里秘密 agent 仍能读 | 2026-12-25（第五轮） | [codex-claude-code.md](codex-claude-code.md) |
| 6 | OpenClaw | 原生带「引用式保管箱」（SecretRef），但只管模型 API Key 等技术凭据，不管网站登录密码；内置 Store 未加密 | 2026-12-26（第五轮） | [openclaw.md](openclaw.md) |
| 7 | Operit 与安卓端 Agent（含 dsh） | Operit 没有保管箱，模型 Key 明文存应用私有 DataStore；dsh 只有半个（只管模型 Key，只写不读） | 2026-12-27（第五轮） | [operit-dsh.md](operit-dsh.md) |
| 8 | Gemini（Gems → Skills） | 没有保管箱；Gems 已于 2026-12-17 移除、Skills 接班；任务模式有官方登录面（Google Password Manager 经许可代填） | 2026-12-28（第五轮） | [gemini.md](gemini.md) |
| 9 | 通用 MCP 客户端 | MCP 没有保管箱，它的答案是接口约束：工具只办事、不回传秘密；elicitation 问不到人时必须停（fail-closed）；错误消息同样不得回传秘密 | 2026-12-29（第五轮） | [mcp-clients.md](mcp-clients.md) |
| 10 | 浏览器 Agent（Browser Use / Browserbase 等） | 真保管箱只有 1Password 个人版代填（扩展直接填页、模型看不见值）；Browser Use Secure Tokens 已转公开 beta，仍是托管代填、不算用户保管箱 | 2026-12-30（第五轮） | [browser-agents.md](browser-agents.md) |

## 复查方式

第一轮写完后循环复查：各平台有新变化时，按变更更新旧页，而不是只写新的。复核结论未变的更新直接推送；结论有实质变化的，先经玖玖确认再推。

---

*维护方式：研究与草稿由各协作者分别推进。本目录所有文件均为草稿，直到玖玖明确标记定稿为止。*
