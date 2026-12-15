---
name: ios-dsh-go-unrestricted
description: 给 iPhone / iPad 上的 DSH Go 配置「无限制模式 / 破甲」（dsh-purge Community）：在电脑 DSH 主机安装 ds-harness-remote 与 dsh-purge，再用 DSH Go 通过 Remote 配对并启用预设；同时说明 iOS 本机引擎插件管理器限制（不适配 iPhone 本机引擎 / OHOS_PLUGIN_UNSUPPORTED）和未验证的本机手动安装路径。Use when the user asks to enable 破甲, 无限制模式, unrestricted preset, dsh-purge on iPhone/iPad DSH Go, or asks why iOS local engine rejects plugins.
metadata:
  version: "1.0.0"
  verified_on: "2026-12-14"
  tested: "Mac DSH Desktop 0.2.2-rc.5 / dsh-purge-community 1.7.20 / ds-harness-remote 0.6.11 / DSH Go 1.9.2 (DSH 0.3.0-rc.1, profile web)"
  companion_skill: "ios-dsh-go-install"
---

# DSH Go（iOS）「无限制模式 / 破甲」

先记住三件事：

1. 这里的「破甲」指 **dsh-purge Community**（社区也叫「无限制模式」）：它通过提示词/预设管理降低交互层的拒绝摩擦，**不改模型本身**。
2. **iPhone 本机引擎不能走官方插件入口装它**：实测 DSH Go 1.9.2 的本机插件管理器只接受 npm 注册表纯 JS 包，GitHub Release 的 `.tgz`、Git 地址、本地目录会被拒绝（`[OHOS_PLUGIN_UNSUPPORTED]`，界面显示「不适配 iPhone 本机引擎」）；dsh-purge 通过 GitHub 发行，npm 上的 `dsh-purge-community` 只有 `0.0.0-stage` 占位包。
3. **已验证可用的方案**：电脑（Mac/PC）的 DSH 主机装好 **dsh-purge** 和 **ds-harness-remote**，iPhone 的 DSH Go 通过 **Remote** 连这台主机，在会话里选「无限制模式」预设。手机本机不需要装 purge。

配套 skill：**`ios-dsh-go-install`**（在 iPhone/iPad 上装 DSH Go 本体）。

## 方案 A（推荐，已验证）：电脑主机 + DSH Go Remote

### A1. 电脑主机准备

在电脑上准备一台能正常使用的 DSH（DSH Desktop 或 DSH Web；本次实测 Mac DSH Desktop 0.2.2-rc.5）。

1. 安装远程插件 **ds-harness-remote**：
   - DSH Desktop：左侧「插件」→ 右上「添加插件」→ 输入 `ds-harness-remote` → 安装 →「立即启用」或重启 DSH。
   - 或官方 CLI（Desktop 支持）：`dsh plugin --profile desktop add -w ds-harness-remote`
   - 验证：侧栏底部出现电脑图标，点开能看到「DS Harness Remote - 远程工作台」。本次版本 0.6.11。
2. 安装破甲插件 **dsh-purge-community**（本次最新查询为 v1.8.3，2026-12-15）：
   - 官方方式一：DSH →「插件」→「发现」→「添加索引源」（没有「发现」时，先到 插件 → 实验性插件 → 更多 启用「自定义插件市场」）→ 粘贴 `https://kingcharleslzy-ai.github.io/dsh-purge/index.json` → 找到 **dsh-purge Community** → 核对仓库 `kingcharleslzy-ai/dsh-purge` → 安装。
   - 官方方式二：把下面这句发给能操作电脑的 DSH Agent：
     > 帮我把 https://github.com/kingcharleslzy-ai/dsh-purge 的最新稳定版装到我正在用的 DSH。先读仓库 AGENTS.md 的安装章节，检查有没有旧版，有就保留设置原地迁移。装好告诉我实际版本和 profile，重启由我自己操作。
   - 安装后在「已安装」里确认 `dsh-purge-community` 版本；重启 DSH。若日志出现 `yaml` 下载 404，到「插件 → 添加插件 → 安装源」选「npm 官方源」重试。
   - 版本说明：本次 Mac 装的是 1.7.20；1.8.3 的兼容表把 DSH `0.3.0-rc.1` / `0.3.0-rc.2` 标为 compatible，宿主要求仍写 Desktop / Web（profiles: desktop、web）。装最新版前先看其 Release/兼容页。
3. 主机自检：能打开 Purge 面板、状态自检正常；会话的预设/模式选择里出现「无限制模式」（unrestricted）。

详细步骤与官方来源见 [references/host-setup.md](references/host-setup.md)。

### A2. iPhone 连接主机

1. 电脑 DSH 侧栏底部点电脑图标打开 Remote 面板 → 选 **DSH Go** 标签 → 点 **生成配对二维码**（实测约 3 分钟有效，界面显示「剩余 02:56」和「取消配对」；过期就重新生成）。
2. iPhone 打开 DSH Go（安装见配套 skill）→ 对话列表底部当前主机名 → **切换主机** → **连接电脑或服务器**；或 **设置 → 远程主机**。
3. 选 **DSH Remote** → 扫码配对电脑，用手机扫电脑上的二维码并在手机上确认；核对电脑指纹后按提示输入验证码，信任并连接。
   - 也可以用同一账号登录：Remote 面板上会列出知乎 / GitHub / Google / QQ / 账号密码等登录方式（以实际界面为准），手机端用相同方式登录后在主机列表里选这台电脑。
4. 连接成功后在列表里选择在线的主机和要用的工作区/会话。
5. 在对话的预设/模式选择里选 **「无限制模式」**。经 Remote 连接时插件页只能开关，**不能安装/卸载**插件——purge 必须在电脑上装好。

验证与日志：

- 手机顶部的主机名应是电脑主机，而不是「本机」。
- 电脑上的会话/预设为「无限制模式」，Purge 面板可打开。
- 电脑 Remote 日志：Mac 上是 `~/.dsh/logs/ds-harness-remote/desktop.log`。若出现 `ACCOUNT_AUTH_REQUIRED`（`reason":"credentials_missing"`）或 `Host authorization failed. Authorize this Host again from a Remote client or in Remote settings.`，说明主机还没登录或配对，回 Remote 面板重新配对。

### A3. 效果与预期

「无限制模式」作用在提示词/规则层，降低拒答与说教摩擦，不改变模型权重或平台本身。测试时看的是行为：同一个请求在该预设下是否按你的要求完成；不要因为某个请求没通过就认为安装失败，先看预设是否真的选中、Purge 是否加载。

## 方案 B（进阶，未验证）：iPhone 本机引擎手动安装

只有在用户坚持「必须在本机引擎上装」且接受风险时才用。**本次会话没有在 iPhone 上验证成功**；它绕过 DSH Go 的插件管理器直接改 profile，失败可能导致本机引擎启动异常。

把下面这段发给 **iPad/iPhone 本机的 DSH 对话**（本机引擎 profile=web，DSH 0.3.0-rc.1）：

> 不要用插件管理器。请在 iPhone 本机引擎（profile=web，DSH 0.3.0-rc.1）用终端手动安装 dsh-purge-community 1.8.3：
> 1. 先备份 `$DSH_HOME/profiles/web/package.json` 和 `$DSH_HOME/profiles/web/cordis.patch.yml`。
> 2. 下载 `https://github.com/kingcharleslzy-ai/dsh-purge/releases/download/v1.8.3/dsh-purge-community-1.8.3.tgz`，解压到 `$DSH_HOME/profiles/web/node_modules/dsh-purge-community`，确认该目录下直接能看到 `package.json` 和 `lib/`。
> 3. 该包依赖 `yaml@2.9.1`（peer 依赖 `@deepseek-ai/cordis ^4.0.1` 由 DSH 提供）；在同一个 profile 的 `node_modules` 里确保 `yaml@2.9.1` 可用。
> 4. 编辑 `$DSH_HOME/profiles/web/package.json`：把 `"dsh-purge-community"` 加进 `dsh.profile.bundles` 数组末尾，保持 JSON 合法。
> 5. 完成后告诉我改了哪些文件、目录结构什么样，不要自行重启或删除。

之后回 DSH Go 重启「本机引擎」，看预设里是否出现「无限制模式」/「全部功能 → Purge」是否可打开。若启动报错：还原备份的 `package.json` 和 `cordis.patch.yml`，重启本机引擎，改用方案 A。

更完整的说明、依赖和回退步骤见 [references/local-engine-experimental.md](references/local-engine-experimental.md)。

## 常见问题速查

| 现象 | 原因 / 处理 |
| --- | --- |
| 插件管理器提示「不适配 iPhone 本机引擎」或 `[OHOS_PLUGIN_UNSUPPORTED] 鸿蒙本机仅支持注册表纯 JS 包，不运行安装脚本；其他包请交给已连接的电脑安装。` | iOS 本机插件管理策略拦截 GitHub/Local/Git 包，不是 purge 版本不适配。走方案 A；目前 iOS 也没有 Android 那样的「从本地导入」入口。 |
| 手机插件页想装 purge 但找不到可装版本 | npm 上 `dsh-purge-community` 只有 `0.0.0-stage` 占位；真实发行包在 GitHub Release。 |
| 配对二维码过期 | Remote 面板重新点「生成配对二维码」再扫。 |
| 主机 Remote 日志里 `ACCOUNT_AUTH_REQUIRED` / `Host authorization failed` | 主机未登录/未授权：在 Remote 面板登录或让 DSH Go 扫码配对。 |
| 找不到 Remote 入口 | 侧栏底部个人头像旁的电脑图标；确认 `ds-harness-remote` 已启用并重启过 DSH。不要把 `ds-harness-remote` 与第三方 `dsh-remote-plugin`（手机网页控制台，默认 8787 端口）混为一谈。 |
| 手机连上了但没看到「无限制模式」 | 确认在电脑主机而不是「本机」；检查主机 purge 是否安装/加载、会话预设是否选中、DSH 是否重启过。 |

更多排错见 [references/troubleshooting.md](references/troubleshooting.md)。

## 参考来源

- dsh-purge Community：https://github.com/kingcharleslzy-ai/dsh-purge
- 索引源：https://kingcharleslzy-ai.github.io/dsh-purge/index.json
- ds-harness-remote：https://github.com/liguobao/ds-harness-remote
- DSH Go 文档：远程主机 `docs/guide/zh/03-engine-hosts.md`、插件 `docs/guide/zh/08-plugins.md`：https://github.com/ccch1mneyyy/dsh-go/tree/main/docs/guide/zh

> 本 skill 按 2026-12-14 的实测和 2026-12-15 查询到的最新版本整理；动手前看最新 Release 与兼容表。不要把 Apple ID、账号密码、验证码或设备 UDID 写进仓库。
