# 电脑主机准备：ds-harness-remote + dsh-purge

目标：让电脑上的 DSH 成为可被 iPhone DSH Go 连接的 Remote 主机，并在这个主机上启用「无限制模式」预设。

本次实测环境（2026-12-14）：Mac、DSH Desktop 0.2.2-rc.5、`dsh-purge-community` 1.7.20、`ds-harness-remote` 0.6.11；手机端 DSH Go 1.9.2（本机引擎 DSH 0.3.0-rc.1）。

## 1. 安装 ds-harness-remote（电脑端）

官方仓库：https://github.com/liguobao/ds-harness-remote

DSH Desktop 方式（本次走通）：

1. 打开 DSH Desktop → 左侧「插件」。
2. 右上「添加插件」→ 输入包名 `ds-harness-remote` → 点「安装」；等待「已安装」。
3. 点「立即启用」，按提示重启/重开 DSH（官方 README 建议重启 Desktop）。
4. 侧栏底部会出现一个电脑图标（Remote 入口），点开显示「DS Harness Remote - 远程工作台」；这就是配对/登录面板。

官方 README 给出的 Desktop CLI 方式：

```bash
dsh plugin --profile desktop add -w ds-harness-remote
```

安装后的主機日志位置（macOS）：`~/.dsh/logs/ds-harness-remote/desktop.log`。正常加载会看到：

```text
[ds-harness-remote] host identity ready {"deviceId":"...","fingerprint":"...","server":"https://dsh.r2049.cn"}
```

在还没登录/配对时看到下面两条是正常的，说明插件已启动但还没授权：

```text
[WARN] [ds-harness-remote] server control connection failed {"code":"ACCOUNT_AUTH_REQUIRED","retryable":false,"phase":"credential_lookup","reason":"credentials_missing"}
[WARN] [ds-harness-remote] Host authorization failed. Authorize this Host again from a Remote client or in Remote settings.
```

（`PI_BINARY_UNAVAILABLE`、`CLAUDE_BINARY_UNAVAILABLE`、`CODEX_BINARY_UNAVAILABLE`、`ANTIGRAVITY_BINARY_UNAVAILABLE` 只是可选的其它后端没装，不影响 DSH 主机远程连接。）

## 2. 安装 dsh-purge（电脑端）

官方仓库：https://github.com/kingcharleslzy-ai/dsh-purge

版本（2026-12-15 查最新 Release）：`v1.8.3`，资产 `dsh-purge-community-1.8.3.tgz`（2,168,222 bytes）。其 package.json 声明：

- `dependencies`: `yaml: 2.9.1`
- `peerDependencies`: `@deepseek-ai/cordis: ^4.0.1`
- `compatibility.dsh`: `>=0.2.1-rc.1 <0.3.0`
- `compatibility.profiles`: `["desktop","web"]`
- `compatibility.dshReleases`: 把 `0.3.0-rc.1`、`0.3.0-rc.2` 标为 `compatible`（连同 `0.2.2-rc.1` 等）

官方 README 的安装方式（从原始 README 摘录其步骤）：

### 方式一：DSH 官方界面（首次安装）

1. 打开 DSH 的「插件 → 发现 → 添加索引源」。如果没有「发现」，先到「插件 → 实验性插件 → 更多」启用「自定义插件市场」。
2. 在「添加索引源」粘贴：

   ```text
   https://kingcharleslzy-ai.github.io/dsh-purge/index.json
   ```

   保存后找到 **dsh-purge Community**。
3. 核对仓库为 `kingcharleslzy-ai/dsh-purge`，点「安装」。完成后到已安装插件列表检查 `dsh-purge-community` 的版本。

如果出现 `GET https://github.com/…/yaml` 和 404：在「插件 → 添加插件 → 安装源」选择「npm 官方源」或你平时可用的私有 npm 源，再重试。

### 方式二：让 AI 装（官方 README 的提示词）

> 帮我把 https://github.com/kingcharleslzy-ai/dsh-purge 的最新稳定版装到我正在用的 DSH。先读仓库 AGENTS.md 的安装章节，检查有没有旧版，有就保留设置原地迁移。装好告诉我实际版本和 profile，重启由我自己操作。

### 方式三：官方 CLI（适用于已装 dsh 的 CLI / Web 用户）

```bash
dsh plugin --profile web add "https://github.com/kingcharleslzy-ai/dsh-purge/releases/download/v1.8.3/dsh-purge-community-1.8.3.tgz"
```

`web` 要换成实际运行的 profile。本项目的 `dsh-purge-community` **通过 GitHub 发行**，不要把它换成裸 npm 包名（npm 上只有 `dsh-purge-community@0.0.0-stage` 占位）。Desktop 用户优先用上面的界面方式，不要为了装插件再用 `npx` 下载另一套宿主。

装完：重启 DSH，在「插件 → 已安装」里看到版本；然后检查主机上是否出现「无限制模式」预设 / Purge 面板。

## 3. 在主机上启用并验证「无限制模式」

- 打开 DSH 会话的模式/预设下拉，选择 **「无限制模式」**（Purge 生成的预设；macOS 主机上曾在会话标题旁看到「无限制模式」）。
- 打开 Purge 面板做一次状态自检，确认没有报错。
- 说明：Purge 的 README 自己把这类能力称作「降低交互层面的摩擦，让 agent 能连续执行任务；不改模型本身」。效果按实际请求验证，不保证每个请求都按预期通过。

## 4. 手机 DSH Go 配对电脑（Remote）

1. 电脑 DSH 侧栏底部点电脑图标，打开「DS Harness Remote - 远程工作台」。
2. 面板顶部的登录选项卡有：`DSH Go`、`知乎`、`GitHub`、`Google`、`QQ`、`DSBot`、`账号密码`（版本不同可能略有差异；本次 0.6.11 面板如此）。
3. 本次实测走通的路径：选 **DSH Go** 标签 → 点 **生成配对二维码** → 出现二维码和倒计时（约 3 分钟，如「剩余 02:56」）+「取消配对」。过期重新生成即可。
4. 手机 DSH Go：对话列表底部当前主机名 → **切换主机** → **连接电脑或服务器**；或 **设置 → 远程主机**。选 **DSH Remote** → **扫码配对电脑** → 扫描电脑上的二维码 → 按提示确认 → 核对电脑指纹（和电脑面板显示一致）→ 输入验证码 → 信任并连接。
   - 如果手机端显示的是「在浏览器中登录」而不是扫码：按 DSH Go 文档，服务器支持时可选择「扫码配对电脑」；先把 App 更新到最新版并登录 DeepSeek 账号。
5. 也可以让电脑主机和手机用同一个第三方账号登录（面板上的登录方式），然后在手机端改选 **DSH Remote**、用同一账号登录后选在线主机。
6. 连接后进入目标工作区和会话；在会话预设里选「无限制模式」。

### 其它连接方式：SSH 主机（可选）

DSH Go 也支持添加 SSH 主机（要求电脑开启 SSH 且装有 DSH）：

1. 手机：远程主机页 → 添加 SSH 主机 → 填主机、用户名，端口默认 22；选密码或私钥。
2. 实例管理默认「托管启动」，启动命令默认 `dsh web`；已有实例选「只连接」，填远端 DSH 端口与启动链接里的 DSH 登录令牌。
3. 测试连接 → 核对主机指纹 → 信任并连接 → 保存并选中主机。

（走 SSH 只连接电脑上的 DSH，purge 仍装在电脑那个 DSH 上。）

## 5. 连接后为什么手机上看不到装插件入口

DSH Go 文档写明：经 DSH Remote 连接时，插件页只能开关插件；安装/卸载要用「获取安装命令」在电脑上执行。因此所有安装动作都在电脑完成，手机只负责连接和使用。

## 6. 不在「本机」主机上操作

iPhone DSH Go 的「本机」是手机自己的引擎（profile web），和电脑主机是两套环境：

- 电脑装的 purge 不会自动出现在手机本机。
- 手机本机的插件管理器拒绝非注册表包（见 `local-engine-experimental.md`）。
- 想用手机本机的「无限制模式」目前只能走未验证的手动 profile 路径（方案 B），或者等官方/插件作者提供 iOS 可安装的注册表纯 JS 发行。
