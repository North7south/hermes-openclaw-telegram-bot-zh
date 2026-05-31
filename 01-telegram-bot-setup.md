# 新配 Telegram Bot

> 在 Hermes（或 OpenClaw）框架下上线一个新的 Telegram bot——配独立的 LLM API key、独立的 SOUL.md（人格定义），多 bot 互不污染。

## 适用场景

- 已经装好 Hermes 或 OpenClaw，`hermes` 命令在 PATH 中可用
- 想再加一个新的 Telegram bot（独立人格、独立配额、独立故障域）
- Mac 终端用户

## 前置条件

- 一个 Telegram 账号
- 一个 LLM 提供商账号（DeepSeek / Anthropic / OpenAI 等），且**会去后台自己创建独立 API key**
- Hermes 或 OpenClaw 已安装，`hermes` 命令可用

> 🔒 **核心安全原则**：任何时候，绝对不要在任何聊天软件的对话框里，向任何 AI 或机器人发送你的真实密码、Key 或 Token。钥匙只能由你自己，在本地终端里默默配置。

---

## 第一步：在 Telegram 创建 Bot

1. 在 Telegram 找到 **@BotFather**
2. 发 `/newbot`
3. 起一个**显示名**（可中文，之后可改）
4. 起一个**用户名**（必须以 `bot` 结尾，全局唯一，例如 `mything_bot`）
5. BotFather 返回的消息里有一行 token：
   ```
   123456789:AAA...
   ```
   **这就是 `TELEGRAM_BOT_TOKEN`，泄露立刻 `/revoke`**

### 顺手在 BotFather 里配好这些

继续发给 @BotFather：

- `/setdescription` — bot 详情页的描述
- `/setabouttext` — 简短自介
- `/setuserpic` — 头像
- `/setcommands` — 斜杠菜单（格式示例：`start - 开始对话`）
- `/setprivacy` — 群里能否读取所有消息：
  - **Enabled（默认）**：只能看到 `@bot 命令` 和回复 bot 的消息
  - **Disabled**：能看到群里所有消息（bot 要在群里主动回应必须关闭）

---

## 第二步：本地创建 profile

```bash
hermes profile create <profile_name>
```

例如 `hermes profile create myfirst`，会在 `~/.hermes/profiles/<profile_name>/` 下生成目录。

确认目录存在：
```bash
ls ~/.hermes/profiles/<profile_name>/
```

---

## 第三步：配置 Telegram Token

```bash
echo 'TELEGRAM_BOT_TOKEN=<你的_token>' >> ~/.hermes/profiles/<profile_name>/.env
```

> ⚠️ **单引号要成对、token 不要带空格**。少了闭合单引号会卡住 shell。

立刻把 `.env` 权限收紧：

```bash
chmod 600 ~/.hermes/profiles/<profile_name>/.env
```

---

## 第四步：放置 SOUL.md（人格定义）

SOUL.md 是 bot 的 system prompt——身份、风格、任务定位、refusal 边界。**必需**，没有它 bot 就是个无人格的裸 LLM。

**怎么拿到 SOUL.md**：让你的 Hermes 协调 bot（或任意 LLM）问你几个定位问题——这个 bot 干什么、分析深度、回答风格、对你的称呼、绝对不做的事情——它会根据你的回答替你生成。无需自己手写或填模板。

拿到 SOUL.md 后，复制到 profile 目录：

```bash
cp <SOUL.md_路径> ~/.hermes/profiles/<profile_name>/SOUL.md
```

---

## 第五步：配置 LLM API Key

去对应平台**自己**创建一个**独立**的 API key（**不要复用**其他 bot 的 key——配额隔离 + 故障定位 + 撤销时不连坐）：

- DeepSeek: https://platform.deepseek.com
- Anthropic: https://console.anthropic.com
- OpenAI: https://platform.openai.com

写进 `.env`：

```bash
echo 'DEEPSEEK_API_KEY=<你的_key>' >> ~/.hermes/profiles/<profile_name>/.env
# 或
echo 'ANTHROPIC_API_KEY=<你的_key>' >> ~/.hermes/profiles/<profile_name>/.env
```

---

## 第六步：启动 gateway

```bash
hermes gateway start --profile <profile_name>
```

（具体命令以版本为准，部分版本是 `<profile_name> gateway start`）

---

## 第七步：首次初始化

在 Telegram 找到你的 bot（`@<bot 用户名>`），发：

```
/sethome
```

这一步把你的 Telegram chat_id 绑定为 bot 的"家"，之后 bot 只响应这个 chat。

---

## 第八步：验证 bot 在线

```bash
curl -s "https://api.telegram.org/bot<TOKEN>/getMe"
```

返回 JSON 里 `"ok": true` 且能看到 bot 的 username，说明 token 有效。

然后在 Telegram 里给 bot 发条消息，验证回复正常。

---

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `getMe` 返回 `"ok": false, "error_code": 401` | token 错了或被 revoke | 找 BotFather 用 `/token` 重发或 `/revoke` 重建 |
| bot 不回消息但 gateway 没报错 | 没 `/sethome` 或 chat_id 错了 | 重发 `/sethome` |
| gateway 启动报 `API_KEY not set` | `.env` 没加载 / 变量名拼错 | 检查 `.env` 文件名、路径、变量拼写 |
| bot 回复但内容很傻 / 跑题 | SOUL.md 写得太宽泛 | 让协调 bot 重新生成一份更具体的 SOUL.md |
| bot 在群里没反应 | BotFather privacy mode 开着 | `/setprivacy` → Disable |
| 群里收到双重回复 | gateway 跑了两个实例 | `ps aux \| grep hermes` 找出多余进程 kill 掉 |

---

## 日常运维

### 停止 / 重启 gateway

```bash
hermes gateway stop --profile <profile_name>
hermes gateway restart --profile <profile_name>
```
（具体命令以版本为准）

### 改了 SOUL.md 或 .env 之后

需要**重启 gateway** 才会加载新内容。bot 不会热重载。

### 看 logs

logs 一般在 `~/.hermes/profiles/<profile_name>/logs/` 或 `~/.hermes/logs/`。bot 不回消息、回得很傻、API 报错都从这里找原因，**别盲猜**。

### 让 bot 24/7 在线

直接 `hermes gateway start` 是前台进程，关电脑或合上盖子就停了。长期在线方案：

- **Mac**：写一个 `launchd` plist 放 `~/Library/LaunchAgents/`，开机自启 + 异常自动重启
- **VPS / 树莓派**：跑在一台一直开着的机器上（最稳）
- **简易方案**：`tmux` 或 `screen` 保持会话，不关电脑即可

### 监控 API 用量 / 费用

每个平台的后台都有 usage dashboard：

- DeepSeek: https://platform.deepseek.com/usage
- Anthropic: https://console.anthropic.com/settings/usage
- OpenAI: https://platform.openai.com/usage

每个 bot 用独立 key 的另一个好处：**哪个 bot 烧钱一目了然**，也方便单独设上限。

---

## 多 bot 共存的目录结构

每个 bot 一个 profile，互不影响：

```
~/.hermes/profiles/
├── bot-a/
│   ├── .env          # bot-a 的 token + key
│   └── SOUL.md       # bot-a 的人格
├── bot-b/
│   ├── .env
│   └── SOUL.md
└── bot-c/
    ├── .env
    └── SOUL.md
```

启动时 `--profile` 指定即可，配额、人格、对话上下文全部独立。

---

## 安全清单

- [ ] 每个 bot 用**独立**的 API key（一个挂了不影响其它）
- [ ] `.env` 文件 `chmod 600`
- [ ] profile 目录不 commit 到 git（或者整个 `~/.hermes/` 在 `.gitignore` 里）
- [ ] token 泄露立刻找 BotFather `/revoke` 重生成
- [ ] 不再用的 bot：BotFather `/deletebot` + 删除 profile 目录 + 平台后台删除独立 API key

---

## 下一步

bot 上线之后，如果想让它操作 Google Sheets / Docs / Drive，看 [`02-google-drive-access.md`](./02-google-drive-access.md)。
