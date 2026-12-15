# ios-dsh-go-unrestricted

**一个给 AI Agent 用的 skill：给 iPhone / iPad 的 DSH Go 配「无限制模式 / 破甲」（dsh-purge Community）。**

核心结论（2026-12-14 实测）：**iPhone 本机引擎的插件管理器装不了 `dsh-purge-community`**（只收 npm 注册表纯 JS 包；会报 `OHOS_PLUGIN_UNSUPPORTED` /「不适配 iPhone 本机引擎」）。已验证可行的路径是：

```text
电脑 DSH 主机（装 ds-harness-remote + dsh-purge-community）
        ↕ DSH Remote（扫码配对 / 同账号）
iPhone DSH Go → 切换主机到电脑主机 → 会话预设选「无限制模式」
```

> 配套 skill：**ios-dsh-go-install**（在 iPhone / iPad 上用 Sideloadly 安装 DSH Go 本体）。

## 文件

```text
ios-dsh-go-unrestricted/
├── SKILL.md                              # Agent 读取的主流程
├── README.md                             # 本文件
├── references/
│   ├── host-setup.md                     # 电脑主机：ds-harness-remote + dsh-purge + 配对
│   ├── local-engine-experimental.md      # 未验证：iPhone 本机手动装 purge
│   └── troubleshooting.md                # 报错/排查/回退
├── LICENSE
└── .gitignore
```

## 怎么用

把整个文件夹放进你所用 agent 的 skills 目录：

```bash
git clone https://github.com/mingjie256/ios-dsh-go-unrestricted ~/.claude/skills/ios-dsh-go-unrestricted
# 或
cp -R ios-dsh-go-unrestricted ~/.agents/skills/ios-dsh-go-unrestricted
# DSH 用户可放 ~/.dsh/skills/ios-dsh-go-unrestricted
```

之后对 agent 说：

> 按这个 skill 给 iPhone 的 DSH Go 配无限制模式 / 破甲

## 已验证环境与版本（2026-12-14 / 2026-12-15 查询）

| 项 | 值 |
| --- | --- |
| 手机端 | DSH Go 1.9.2；本机引擎 DSH 0.3.0-rc.1，profile `web` |
| 电脑主机（实测） | macOS，DSH Desktop 0.2.2-rc.5 |
| Remote 插件 | `ds-harness-remote` 0.6.11 |
| 破甲插件（实测） | `dsh-purge-community` 1.7.20；2026-12-15 最新 Release 为 1.8.3 |
| 1.8.3 兼容声明 | DSH `0.3.0-rc.1` / `0.3.0-rc.2` 标 `compatible`；profiles: `desktop`、`web`；`dependencies: yaml 2.9.1`；peer `@deepseek-ai/cordis ^4.0.1` |
| 手机本机插件管理器 | 拒绝 GitHub tgz/Git/本地目录：`[OHOS_PLUGIN_UNSUPPORTED] ...`；iOS 无「从本地导入」入口 |

## 为什么不在 iPhone 本机装

- 移动本机插件管理器只接受 npm 注册表纯 JS 包、不跑安装脚本；`dsh-purge-community` 来自 GitHub Release，npm 上只有 `0.0.0-stage` 占位包。
- DSH Go 官方文档写明：iOS 没有 Android 的「从本地导入」入口；经 DSH Remote 连接时插件页只能开关，安装/卸载要在电脑上做。
- 所以「在电脑装好 + 手机 Remote 用」是目前最稳、可复现的方案。

## 主机侧最短步骤

1. 电脑 DSH → 插件 → 添加插件：`ds-harness-remote` → 安装 → 启用/重启。
2. 电脑 DSH → 插件 → 发现 → 添加索引源：`https://kingcharleslzy-ai.github.io/dsh-purge/index.json` → 安装 **dsh-purge Community** → 重启 DSH。
3. 电脑 DSH 侧栏底部电脑图标 → Remote 面板 → **DSH Go** 标签 → **生成配对二维码**。
4. 手机 DSH Go → 切换主机 → 连接电脑或服务器 → DSH Remote → **扫码配对电脑** → 确认指纹/验证码 → 连接。
5. 在会话预设中选择 **「无限制模式」**。

完整步骤和官方依据见 `references/host-setup.md`。

## 未验证的部分

`references/local-engine-experimental.md` 里的方法（让手机本机 Agent 用终端把 tarball 解压进 profile、改 `package.json` 的 `dsh.profile.bundles`）是绕过插件管理器的实验路径，本次没有在 iPhone 上验证成功。失败时按文档还原备份并改用 Remote 主机方案。

## 来源

- dsh-purge Community：https://github.com/kingcharleslzy-ai/dsh-purge（索引：https://kingcharleslzy-ai.github.io/dsh-purge/index.json）
- ds-harness-remote：https://github.com/liguobao/ds-harness-remote
- DSH Go：https://github.com/ccch1mneyyy/dsh-go（文档 `docs/guide/zh/03-engine-hosts.md`、`08-plugins.md`）
- DSH Go 安装见配套仓库 `ios-dsh-go-install`

## 注意

- 不要把 Apple ID、账号密码、验证码、设备 UDID 写进任何仓库或发给别人。
- 只从官方仓库/Release/索引安装；不明来源的同名插件可能被改包。
- 「无限制模式」只作用于提示词/预设层，不改模型；使用效果按实际请求验证。
- 版本与界面会变，动手前先看最新 Release / 兼容表。

## License

MIT
