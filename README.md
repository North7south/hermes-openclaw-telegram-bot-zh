# hermes-openclaw-telegram-bot

**Hermes Agent / OpenClaw** 框架下，给自己搭一个 Telegram AI bot 的中文操作手册。覆盖 bot 上线、Google Drive / Sheets / Docs 隔离授权。

## 这是什么

一份**实战 SOP**（标准作业流程），不是教程或代码库。照着每一步点，就能把一个新的 Telegram AI bot 跑起来，并安全地接入 Google Sheets / Docs。

强调"安全隔离"——bot 只能读写它自己创建的文件，碰不到你 Drive 里的其它东西。

## 适合谁

- 已经听说过 **Hermes Agent** 或 **OpenClaw**，想给自己搭一个个人 AI bot
- 用 Mac
- 看得懂中文
- 想要"自己掌控、隐私隔离"的本地化 AI 助手，不想把数据交给云端 SaaS

## 文档顺序

按编号读：

1. **[`01-telegram-bot-setup.md`](./01-telegram-bot-setup.md)** — 新配一个 Telegram bot 上线
2. **[`02-google-drive-access.md`](./02-google-drive-access.md)** — 给 bot 配 Google Drive / Sheets / Docs 隔离访问

先 01 再 02。没有 01 上线的 bot，02 拿到的 Google 凭据没人用。

## 通用原则

- **专用账号**：Google 用专用账号、Telegram 用专用账号、每个 bot 用专用 LLM API key——架构级隔离，比任何运行时安全措施都重要
- **本地配置**：Token / Key 只在本地终端配置，**从不**发到任何聊天软件
- **隔离权限**：能用 `drive.file` 就不用 `drive`，能用 `documents.readonly` 就不用 `documents`——最小权限原则

## 前置条件

- Hermes Agent 或 OpenClaw 已安装（安装方式见各自官方 README）
- Mac 终端
- Telegram 账号、Google 账号（建议都用专用账号，跟主账号物理隔离）
- 一个 LLM 提供商账号（DeepSeek / Anthropic / OpenAI 等）

## 反馈

发现错漏欢迎开 Issue。

## License

MIT
