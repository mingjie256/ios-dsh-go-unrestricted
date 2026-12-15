# 排错速查（DSH Go 破甲 / Remote）

## 1. 手机本机插件管理器

### 现象

在 iPhone DSH Go 的本机对话里让 agent 安装 `dsh-purge-community`，结果：

```text
[OHOS_PLUGIN_UNSUPPORTED] 鸿蒙本机仅支持注册表纯 JS 包，不运行安装脚本；其他包请交给已连接的电脑安装。
```

同时返回 `changed: false`，没有写入磁盘；插件管理界面显示「不适配 iPhone 本机引擎」。

### 原因

- DSH Go 的移动端插件管理策略只允许 npm 注册表里的纯 JS 包，拒绝 GitHub Release 的 `.tgz`、Git 地址、本地目录、带安装脚本的包。
- 这条策略来自 `runtime/patches/ohos/dsh-plugin-manager.diff` 一类的移动端补丁；iPhone 和鸿蒙共用这套限制（报错文案里写着「鸿蒙」）。
- DSH Go 文档：**从本地导入仅 Android**，iOS 没有本地导入入口；经 DSH Remote 连接时插件页只能开关，不能装卸。
- `dsh-purge-community` 的 npm registry 元数据只有 `0.0.0-stage` 占位包，真实发行包在 GitHub Release。

### 处理

- 首选：不要在手机本机装。按 `SKILL.md` 的方案 A，在电脑 DSH 主机装 purge + `ds-harness-remote`，手机通过 Remote 使用。
- 备选：实验性的本机手动安装（未验证），见 `local-engine-experimental.md`。
- 不建议：反复尝试插件管理器安装、把 `.tgz` 改后缀当 npm 包、用市场索引硬塞 —— 都会在原策略前失败。

## 2. 主机 Remote 相关

### Remote 面板打不开 / 侧栏没有入口

- 确认 DSH Desktop 插件页里 `ds-harness-remote` 已安装且开关打开；安装/启用后重启 DSH。
- 入口在侧栏**底部**（个人头像旁）的电脑图标，不在左侧主导航里。
- 本次实测版本 0.6.11，面板标题「DS Harness Remote - 远程工作台」。

### 日志出现 `ACCOUNT_AUTH_REQUIRED` / `Host authorization failed`

主机日志（macOS）：

```text
~/.dsh/logs/ds-harness-remote/desktop.log
```

看到：

```text
[WARN] [ds-harness-remote] server control connection failed {"code":"ACCOUNT_AUTH_REQUIRED","retryable":false,"phase":"credential_lookup","reason":"credentials_missing"}
[WARN] [ds-harness-remote] Host authorization failed. Authorize this Host again from a Remote client or in Remote settings.
```

处理：在 Remote 面板登录一个支持的账号（知乎 / GitHub / Google / QQ / 账号密码，以界面为准），或选 `DSH Go` 标签生成二维码，用手机 DSH Go 扫码配对。配对成功后主机会被授权；日志里出现 `host identity ready` 只说明插件启动了，不代表已经登录。

### 二维码过期

界面显示倒计时（约 3 分钟，实测看到「剩余 02:56」）。过期就回 Remote 面板重新点「生成配对二维码」，再扫一次，别一直扫旧码。

### 指纹 / 验证码

DSH Go 首次连接会要求核对主机指纹；和电脑面板上显示的指纹一致再点信任。服务器支持「扫码配对电脑」时会提示输入验证码（以 App 实际提示为准）。不确定时取消重来。

### 手机上看不到主机 / 列表为空

- 主机是否在线、`ds-harness-remote` 是否在运行（看日志）。
- 登录方式是否一致：账号登录用同一账号；扫码用当前主机生成的二维码。
- 主机网络是否可达 dsh.r2049.cn（默认服务端地址）；主机 Remote 面板底部显示授权服务域名。
- 手机 DSH Go 是否在最新版本（本次 1.9.2）。

### 启动日志里 `PI/CLAUDE/CODEX/ANTIGRAVITY_*_UNAVAILABLE`

这些是其它 ACP 后端的可选二进制缺失（例如 `spawn /Users/.../agy ENOENT`），不影响 DSH 主机本身的连接与对话。

## 3. dsh-purge 安装 / 生效

### 索引安装失败 / 找不到 dsh-purge Community

- 确认 DSH 插件页有「发现」标签；没有时到 插件 → 实验性插件 → 更多 打开「自定义插件市场」。
- 添加索引源 `https://kingcharleslzy-ai.github.io/dsh-purge/index.json` 后刷新。
- 核对仓库为 `kingcharleslzy-ai/dsh-purge`，不要在不明来源装同名包。

### `GET https://github.com/…/yaml` 404

官方 README 给的解法：在「插件 → 添加插件 → 安装源」选择「npm 官方源」（或你平时可用的私有 npm 源），然后重试。这个「安装源」字段用于下载 `yaml` 等 npm 依赖。

### 安装后预设里没有「无限制模式」

- 装完后重启 DSH；在「插件 → 已安装」确认版本是 `dsh-purge-community` 且开关打开。
- 打开 Purge 面板看状态自检。先确认主机上出现了预设，再到手机上看。
- 不同客户端外壳/内核版本的菜单可能不同；确认手机当前连的是这台主机，不是「本机」。

### 效果不符合预期

Purge 的 README 把它定位为「降低交互层面的摩擦」（提示词/预设管理、状态自检、备份回滚），不改变模型本身。某些请求仍可能被模型拒绝；改进请求措辞或检查预设是否正确选中。不要把「破甲」理解为对模型能力的改变。

## 4. 插件混淆与端口

- **ds-harness-remote**（liguobao）：DSH 的 Remote 插件/协议，DSH Go 原生支持；本次用于 Mac 主机 ↔ iPad DSH Go。安装后本地没有新开 8787 之类的监听端口（本次实测只有 DSH 自己的本地端口），主要走出站连接到 `https://dsh.r2049.cn` 等服务器。
- **dsh-remote-plugin**（Blank-not-black）：另一个社区项目，给手机浏览器用的「手机远程控制台」，默认网关端口 8787，令牌在 `~/.dsh-remote/token`。不要和 ds-harness-remote 混装或混用文档。
- 如果 8787 被其它程序占用（例如本次 Mac 上别的本地服务），排查 `lsof -nP -iTCP:8787 -sTCP:LISTEN`，别把它当成 ds-harness-remote 报错。

## 5. 回退

- 手机本机手动安装实验失败：还原之前备份的 `$DSH_HOME/profiles/web/package.json` 与 `cordis.patch.yml`，重启本机引擎；或进安全模式启动并检查。
- 主机 purge 出问题：按 purge 自带的备份/回滚或重装；先停用插件再排查。
- Remote 连接不上：保留 `~/.dsh/logs/ds-harness-remote/desktop.log` 的错误行，确认是授权、网络还是 App 版本问题，再动配置。
