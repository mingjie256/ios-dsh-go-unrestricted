# iPhone 本机引擎装 dsh-purge（实验性，未验证）

> 状态：截至 2026-12-14，本次会话**没有在 iPhone 上验证成功**。可验证、可用的路径是电脑主机 + DSH Go Remote（见 [host-setup.md](host-setup.md)）。本文只给愿意承担风险、且能自己看日志回退的用户参考。

## 为什么会失败

1. iPhone 上的 DSH Go 1.9.2 本机引擎是 DSH `0.3.0-rc.1`、profile `web`。在对话里用插件管理器尝试安装时被拒绝：

   ```text
   [OHOS_PLUGIN_UNSUPPORTED] 鸿蒙本机仅支持注册表纯 JS 包，不运行安装脚本；其他包请交给已连接的电脑安装。
   ```

   界面也会显示「不适配 iPhone 本机引擎」。尝试的两种包源（固定版本 TGZ、Git 提交）都返回 `changed: false`，没有写盘。

2. DSH Go 的插件管理实现里有平台策略（本项目 `runtime/patches/ohos/dsh-plugin-manager.diff`）：

   ```js
   const OHOS_PLUGIN_UNSUPPORTED_MESSAGE = "[OHOS_PLUGIN_UNSUPPORTED] 鸿蒙本机仅支持注册表纯 JS 包，不运行安装脚本；其他包请交给已连接的电脑安装。";
   // 安装入口：
   if (process.platform === "openharmony" && parsed.kind !== "registry") return refused("invalid-spec", "鸿蒙本机仅支持注册表中的纯 JS 插件；Git、本地路径和直接归档请交给已连接的电脑安装。");
   ```

   也就是说：移动本机只放行 npm registry 纯 JS 包。iPhone 和鸿蒙走的是同一类移动端限制。

3. DSH Go 官方插件文档也写明：**从本地导入仅 Android，iOS 没有这个入口**；经 DSH Remote 连接时插件页只能开关，不能装卸。

4. `dsh-purge-community` 的发行在 GitHub Release（`dsh-purge-community-<版本>.tgz`，`preferred: tarball`），npm registry 上的 `dsh-purge-community` 只有 `0.0.0-stage` 占位包（2026-12-15 查询）。

结论：官方插件入口在 iOS 本机走不通；除非插件作者发布真正可用的 npm 纯 JS registry 包，或 DSH Go 放开 iOS 本机安装。

## 未验证的手动路径

前提：DSH Go 的本机引擎能通过它自己的 Agent 工具运行终端命令并读写 `$DSH_HOME/profiles/web`。如果终端跑在隔离环境里、看不到 App 的 profile 目录，这条路直接作废。

步骤（把整段发给 iPad/iPhone 本机的 DSH 对话）：

> 不要用插件管理器。请在 iPhone 本机引擎（profile=web，DSH 0.3.0-rc.1）用终端手动安装 dsh-purge-community 1.8.3：
>
> 1. 先备份 `$DSH_HOME/profiles/web/package.json` 和 `$DSH_HOME/profiles/web/cordis.patch.yml`。
> 2. 下载 `https://github.com/kingcharleslzy-ai/dsh-purge/releases/download/v1.8.3/dsh-purge-community-1.8.3.tgz`，解压到 `$DSH_HOME/profiles/web/node_modules/dsh-purge-community`；确认该目录下面直接能看到 `package.json`、`lib/`。
> 3. 该包依赖 `yaml@2.9.1`，peer 依赖 `@deepseek-ai/cordis ^4.0.1`（由 DSH 提供）；确保 profile 的 `node_modules` 里能解析到 yaml@2.9.1。
> 4. 编辑 `$DSH_HOME/profiles/web/package.json`：把 `"dsh-purge-community"` 加进 `dsh.profile.bundles` 数组末尾；保持 JSON 合法。
> 5. 完成后告诉我修改的文件和目录结构，不要重启、不要删除已有文件。

然后：

1. 回 DSH Go「设置 → 本机引擎」重启本机引擎。
2. 看预设列表是否出现「无限制模式」，或「全部功能」/插件的 Purge 面板是否能打开。
3. 如果本机引擎启动失败：把备份的 `package.json` 和 `cordis.patch.yml` 还原后重启；或进「以安全模式启动」，再回「恢复正常模式」前先处理插件。

## 风险清单

- 本机引擎可能不加载非 registry 来源的 bundle；成功概率未知。
- 引擎文件由 App 管理，升级/重置本机引擎可能覆盖手工安装的文件。
- dsh-purge 主要验证的是官方 Desktop / Web 宿主；手机本机引擎的补丁锚点适配（仓库提到过 dsh-go 锚点）不是 iOS 真机验证。
- 改错 `package.json` 可能让本机引擎起不来；务必先备份，且不要动 `cordis.yml` 等不该动的文件。
- 若这一路走不通，不要在手机本机上继续反复折腾；老老实实用电脑主机 + Remote（方案 A），或者直接等作者提供正式可分发的纯 JS registry 包。

## 与「纯 JS registry 包」相关的现状

- `dsh-purge-community` npm：`0.0.0-stage`（占位，不是真正的版本；不要 `dsh plugin add dsh-purge-community`）。
- DSH Go 的 iPhone 插件管理只放行 registry 纯 JS 包；而真正的 purge 包只从 GitHub Release 发。两件事叠在一起，才导致「不适配 iPhone 本机引擎」。
