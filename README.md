# 2026 Clash官网下载与全平台客户端维护清单（Clash Verge Rev / FlClash / 小火箭 / 鸿蒙）

> 核对月份：2026 年 12 月｜持续整理仍在维护的开源与主流代理客户端官方发布页，解决 **Clash for Windows / ClashX 停更替代、订阅导入报错与连不上排查**。

**快速跳转：** [各平台官方下载表](#一2026-全平台-clash--mihomo-客户端官方下载速查) · [CFW/ClashX 停更替代](#二clash-for-windows--clashx-停更后用什么替代) · [订阅导入 4 步](#三新手订阅导入与-tun-模式-4-步核对清单) · [连不上报错速查](#四常见导入与连接报错速查表)

---

## 一、2026 全平台 Clash / Mihomo 客户端官方下载速查

> **重要提醒**：老版 Clash for Windows（CFW）、ClashX、Clash for Android 已停更多年，**不支持 VLESS、Hysteria 2、AnyTLS、SS-2022 等 2026 常见新协议**。导入订阅出现报错、空白节点或全超时，优先从下表更换维护版客户端（仅收录官方 GitHub Releases 与官方商店地址，避免下载来路不明的第三方打包文件）。

| 系统平台                      | 推荐维护版客户端           | 底层内核                 | 官方下载入口                                                 | 核心特点与适用人群                                          |
| :---------------------------- | :------------------------- | :----------------------- | :----------------------------------------------------------- | :---------------------------------------------------------- |
| **Windows / macOS / Linux**   | **Clash Verge Rev**        | Mihomo (Clash Meta)      | [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) | **桌面端首选**，支持 TUN 虚拟网卡、全局扩展覆写脚本与全协议 |
| **Windows / macOS / Android** | **FlClash**                | Mihomo                   | [GitHub Releases](https://github.com/chen08209/FlClash/releases) | 多端统一界面、上手直观，适合电脑与安卓同步习惯的用户        |
| **Windows**                   | **v2rayN**                 | Xray / sing-box / Mihomo | [GitHub Releases](https://github.com/2dust/v2rayN/releases)  | 轻量老牌多内核客户端，适合偏爱经典节点列表的用户            |
| **Android**                   | **Clash Meta for Android** | Mihomo                   | [GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) | 安卓端原生 Mihomo 客户端，稳定省电、规则兼容好              |
| **iOS / iPadOS**              | **Shadowrocket（小火箭）** | 自研                     | [App Store（非国区）](https://apps.apple.com/app/id932747118) | 需美区等海外 Apple ID 一次性买断，协议兼容最全              |
| **iOS / macOS**               | **Stash / Loon**           | Clash / 自研             | 非国区 App Store 搜索                                        | 适合重度 Clash 规则玩家或苹果生态精细分流需求               |
| **鸿蒙 HarmonyOS NEXT**       | **ClashBox**               | Mihomo / sing-box        | [GitHub Releases](https://github.com/xiaobaigroup/ClashBox/releases) | 适配纯血鸿蒙系统的开源代理客户端                            |

---

## 二、Clash for Windows / ClashX 停更后用什么替代？

很多老教程还在推荐已经删库停更的老软件，2026 年建议直接按平台平替，迁移时只需把原订阅链接重新导入新客户端即可：

- **原 Windows Clash for Windows 用户** → 首选 **Clash Verge Rev**（界面最接近、支持 Mihomo 全协议与 TUN 模式）或 **FlClash**；
- **原 macOS ClashX / ClashX Pro 用户** → 首选 **Clash Verge Rev**（Apple Silicon 与 Intel 均提供安装包）或 **FlClash**；
- **原 Android 旧版 Clash for Android 用户** → 改用 **Clash Meta for Android** 或 **FlClash**；
- **iOS 用户** → 直接更新 App Store 里的最新版 **Shadowrocket**（老版本同样会遇到 VLESS / Hysteria 2 无法识别）。

---

## 三、新手订阅导入与 TUN 模式 4 步核对清单

1. **先校准系统时间（最易忽略）**：电脑或手机本地时间与标准时间相差超过 **60 秒**，会导致 VMess、Trojan、VLESS 等协议全部握手超时。Windows 用户在“设置 → 时间和语言”点「立即同步」即可。
2. **复制完整订阅链接导入**：在 Clash Verge Rev 左侧点「配置（Profiles）」→ 顶部粘贴订阅 URL → 点「导入」并选中该配置；手机端小火箭点右上角 `+` → 类型选 `Subscribe` 粘贴导入。
3. **日常用「规则模式（Rule）」，终端/游戏再开「TUN 模式」**：
   - 规则模式可让国内网站直连、海外服务走代理，速度快且省流量；
   - 如果浏览器正常但 **PowerShell / 终端 CLI（Git、Node、Claude Code、Codex）超时**，在客户端开启 **TUN 模式**（Windows 需先安装并启用服务模式），或为终端单独设置代理端口。
4. **自定义基础分流规则参考**：本仓库 [`configs/basic-rules.yaml`](./configs/basic-rules.yaml) 整理了一份干净的 Mihomo 基础 DNS 与常用 AI 分流配置片段，可按需修改策略组名称使用。

---

## 四、常见导入与连接报错速查表

| 报错现象                                    | 最常见原因                                          | 优先解决步骤                                                 |
| :------------------------------------------ | :-------------------------------------------------- | :----------------------------------------------------------- |
| **导入订阅提示配置解析失败 / 无节点**       | 客户端版本过旧，不支持 VLESS、Hysteria 2 或 SS-2022 | 卸载旧版，按上表安装最新版 Clash Verge Rev / FlClash / Shadowrocket |
| **订阅链接拉取超时 / 403 / 无法更新**       | 本地宽带屏蔽订阅域，或残留了旧系统代理端口          | 先关闭旧客户端系统代理重试，或临时切手机热点更新一次订阅     |
| **节点测速有延迟，但网页全部打不开**        | 端口冲突，或浏览器装了 SwitchyOmega 等冲突代理插件  | 停用浏览器第三方代理扩展，检查客户端是否已开启「系统代理」   |
| **浏览器能上，终端 / 客户端软件连不上**     | 系统代理不会接管全部底层流量                        | 开启客户端 **TUN 虚拟网卡模式**，或手动配置 `HTTP_PROXY` / `HTTPS_PROXY` |
| **ChatGPT / Claude / 流媒体提示地区不可用** | 策略组用了自动测速，把流量切到了香港等不支持地区    | 为 AI 或流媒体建单独的 `select` 手动策略组并固定支持地区节点 |
| **原本正常，突然所有节点全部 Timeout**      | 订阅节点更新、本地系统时钟偏移，或 DNS 缓存污染     | 校准系统时间 → 客户端刷新订阅 → 清理 DNS 缓存后重启客户端    |

---

## License

[MIT](./LICENSE)
