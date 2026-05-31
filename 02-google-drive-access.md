# 给 Bot 配 Google Drive / Sheets / Docs 隔离访问

> 给 bot 配 Google Drive、Sheets、Docs 的**隔离访问权限**。bot 只能读写它自己创建的文件，**碰不到你 Drive 里的其他东西**。

通过 Google Cloud Console 为 bot 创建一个 OAuth 凭据，使用 `drive.file` 等隔离权限，确保 bot 无法触碰你的 Gmail、日历、或 Drive 里的历史文件。

## 适用场景

- 想让 bot 能创建并维护 Google Sheets / Docs，但**不希望它读取 Drive 里的其他文件**
- 不想交出全域 Drive 权限（`drive`），只想用文件级隔离权限（`drive.file`）
- 每个 bot 持有独立的 OAuth Client，互不干扰

## 前置条件

- **一个专用的 Google 账号，跟你的主账号物理隔离**（这是最关键的安全前提——AI 自动化用的所有 Google 服务都跑在这个独立账号下，主账号的邮件 / 文件 / 隐私彻底不暴露）
- 一台 Mac（终端命令以 Mac 为准）
- bot 已经上线（参见 [`01-telegram-bot-setup.md`](./01-telegram-bot-setup.md)）

## 工作流：bot 引导，本文档是详细对照

授权流程**由 bot 主导**——你先在 Telegram 里跟 bot 说一句：

> "我要给你配 Google Sheets/Docs 授权，你来引导我一步步做。"

bot 会告诉你每一步要在哪里操作、需要哪些 scopes、最后要把什么发回去。

**本文档的作用**：bot 让你在 Google Cloud Console 操作时，你照着这份 SOP 看每一步具体怎么点。

## ⚠️ 重要警告（开始前必读）

1. **强烈建议把应用 Publish 到 In production**（见第二步最后）
   - 默认创建出来的应用处于 **Testing** 状态，此状态下 refresh token **仅 7 天有效**，过期后 bot 会突然失效
   - **Publish App ≠ 提交 Google 审核**。Publish 只是状态切换按钮，不会触发任何审核。个人自动化用 sensitive scopes（Sheets / Docs）完全可以 publish，授权时仍会显示"未验证"红色警告，但能正常使用
   - Publish 之后，refresh token 长期有效，**不再 7 天过期**
   - ⚠️ **重要陷阱**：在 Publish 之前已经拿到的 token 不会因为 publish 而自动延期。Publish 后**必须重新走一次第五步**才能拿到不过期的 token

2. **打开授权链接时会看到"未验证应用"红色警告页**
   - 这是正常的，因为应用没经过 Google 审核
   - 点 **Advanced（高级）** → **Go to <项目名> (unsafe)** 继续

3. **JSON 文件和最终的授权码都是密钥**
   - 不发到任何聊天软件、邮件、Discord、Slack
   - 不 commit 到 git（在 `.gitignore` 里加上 `client_secret*.json`、`.env`、`token.json`）
   - 只在本地终端配置

---

## 第一步：创建项目并启用 API

1. 打开项目选择器：https://console.cloud.google.com/projectselector2/home/dashboard
2. 点击右上的 **CREATE PROJECT（创建项目）**
3. **Project name** 填一个语义化名称（建议 `<bot 名>-<用途>`，例如 `mybot-sheets`），点击 **CREATE**
4. 创建完成后，**确认页面顶部下拉框选中的是这个新项目**（容易选错）
5. 打开 API 库（把 `<项目 ID>` 替换为实际值）：
   `https://console.cloud.google.com/apis/library?project=<项目 ID>`
6. 搜索 **Google Sheets API**，进入后点蓝色 **ENABLE**
7. 搜索 **Google Drive API**，进入后点 **ENABLE**

> 如果 bot 还要创建 Docs，再启用一次 **Google Docs API**。

---

## 第二步：配置 OAuth 同意屏幕

1. 打开 OAuth 配置页：
   `https://console.cloud.google.com/auth/overview/create?project=<项目 ID>`
2. **Audience** 选择 **External**（个人 Google 账号必选）
3. 点 **Next**，页面展开下方表单
4. **Contact Information** 填入你这个专用账号的邮箱
5. 继续向下滚动到 **Test users**，把**这个专用账号邮箱加进去**
6. 点底部蓝色 **Create**
7. **创建完成后回到 Audience 页**，找到 **Publish App** 按钮，点击 → 确认
   - Publishing status 从 "Testing" 变为 "In production"
   - **这一步强烈推荐做**，否则 refresh token 7 天过期
   - 不会触发 Google verification，可以放心点

> Test users 只在 Testing 状态下生效。Publish 到 In production 后，Test users 名单失效（你自己一直能用）。

---

## 第三步：创建凭据并下载 JSON

1. 打开凭据管理页：
   `https://console.cloud.google.com/auth/clients?project=<项目 ID>`
2. 点 **+ CREATE CLIENT**
3. **Application type** 选 **Desktop app**
4. **Name** 保持默认或改成有辨识度的名字，点 **Create**
5. 弹窗直接关闭
6. 在凭据列表里找到刚创建的这一行，点右侧的**下载图标**（向下箭头）
7. 浏览器会下载 `client_secret_XXX.json` 到 Downloads 目录

> 立刻把这个 JSON 备份到一个安全的地方（例如 1Password 或加密盘）。丢了可以从控制台重下（`client_id` 和 `client_secret` 不变，已有授权继续有效）。**泄露了一定要立即在控制台 Reset secret**。

---

## 第四步：获取 JSON 文件的绝对路径

在 Mac 终端运行：

```bash
ls ~/Downloads/client_secret_*.json
```

复制输出的完整路径备用。

---

## 第五步：手动构建授权链接（关键步骤：限定权限范围）

bot 自动生成的授权链接通常会塞进全域权限（Gmail / Calendar / 全 Drive 读写）。**手动构造一个只含必要权限的链接，是隔离的核心**。

1. 打开下载的 JSON，找到 `client_id` 字段，复制它的值（以 `apps.googleusercontent.com` 结尾的长字符串）

2. 把下面的模板里 `<CLIENT_ID>` 替换为你刚复制的值：

   ```
   https://accounts.google.com/o/oauth2/auth?client_id=<CLIENT_ID>&redirect_uri=http://localhost&response_type=code&access_type=offline&prompt=consent&scope=https://www.googleapis.com/auth/drive.file+https://www.googleapis.com/auth/spreadsheets
   ```

   > **必须带 `access_type=offline&prompt=consent`**，否则拿不到 refresh token，bot 每小时就要重新授权。

3. **Scope 按需调整**（`scope=` 后面）：

   | Scope | 作用 | 隔离级别 |
   |---|---|---|
   | `drive.file` | 只能读写**本应用创建**的 Drive 文件 | 🔒 最高 |
   | `spreadsheets` | 读写本应用接触的 Sheets | 🔒 高 |
   | `documents` | 读写本应用接触的 Docs | 🔒 高 |
   | `documents.readonly` | **只读** Docs（不能创建） | 🔒 高 |

   ⚠️ 想让 bot **新建** Docs，用 `documents` 不要用 `documents.readonly`。

4. 替换好的完整链接粘到浏览器打开

5. 选择那个**专用 Google 账号** → 看到 **"Google hasn't verified this app"** 红色警告 → 点 **Advanced（高级）** → **Go to <项目名> (unsafe)** → **Continue**

6. 在权限勾选页，**所有复选框全部勾上**（每一项都是你刚在 scope 里指定的，本来就需要），点 **Continue**

7. 浏览器跳转到 `http://localhost/?code=4/0A...&scope=...`。页面本身打不开（localhost 没起服务），但**地址栏里完整的 URL 就是你要的东西**。复制整段地址栏内容。

---

## 第六步：交付给 bot

把以下三样在**本地终端**或**本地配置文件**里交给 bot（**不发聊天软件**）：

1. **JSON 文件的绝对路径**（第四步）
2. **JSON 文件的完整内容**（第三步下载的文件）
3. **包含 `code=` 的完整 localhost 跳转链接**（第五步最后）

bot 用 `code` 换取 access token + refresh token，之后靠 refresh token 长期维持访问。

---

## 验证授权是否生效

让 bot 尝试：

1. ✅ 新建一个 Sheet → 应该成功
2. ✅ 读取这个新建的 Sheet → 应该成功
3. ✅ 列出 Drive 里其它已有文件 → 应该返回空 / 仅本应用创建的文件 —— 这就是 `drive.file` 在保护你

---

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `Access blocked: <项目名> has not completed the Google verification process` | 没把自己加到 Test users（Testing 状态下才需要） | 回第二步加邮箱；或者直接 Publish App |
| 7 天后 bot 失效，报 `invalid_grant` | Testing 模式 refresh token 过期 | 重走第五步；**长期方案 = Publish App 然后重新授权一次** |
| 已经 Publish 了但 token 还是 7 天过期 | Publish *之前*拿到的 token 不会自动延期 | Publish 之后**必须重新走第五步**拿新 token |
| `code` 用一次就失效 | OAuth code 是一次性的 | 重走第五步拿新 code |
| 链接里没有 `code=` 只有 `error=` | 拒绝了授权或勾选项不全 | 重走第五步，全勾上 |
| bot 能创建但读不到旧文件 | `drive.file` 的设计，不是 bug | 想读旧文件需要换更宽的 scope（不建议） |

---

## 安全清单

- [ ] 用的是**专用 Google 账号**，不是主账号
- [ ] JSON 没发到任何聊天软件
- [ ] `.gitignore` 加上 `client_secret*.json`、`.env`、`token.json`
- [ ] bot 的 `.env` 收紧权限：`chmod 600 <path>`
- [ ] 不再用的 bot，在 Cloud Console 里删掉对应 OAuth Client

---

## 为什么 `drive.file` 是最高隔离

权限名带 "Google Drive" 听起来很大，但描述里关键句是：**"only the specific Google Drive files you use with this app"**（仅限本应用接触过的特定文件）。

- ✅ **允许**：bot 新建文件 → 对自己建的文件有完整读写权限
- ❌ **禁止**：读取你云盘里任何**它没创建过**的文件——哪怕它知道文件 ID，Google 服务器底层直接拒绝

这是 Google 能提供的最高级别隐私隔离。
