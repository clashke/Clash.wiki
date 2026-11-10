# macOS Clash 客户端指南：菜单栏与完整设置窗口、Intel 与 Apple 芯片安装包

这个 Wiki 面向 Mac 用户，按“菜单栏操作还是完整设置窗口”以及“Intel 还是 Apple 芯片”整理 macOS 上的 Clash 类客户端，并说明从旧版 ClashX 迁移的方法。系统要求和安装包信息来自各项目 README、官方文档或 2026-11-06（太平洋时间）查看到的 GitHub Releases；版本更新后请以发布页为准。

## 先确认芯片

苹果菜单 >“关于本机”：Apple 芯片的 Mac 显示“芯片”，Intel 的 Mac 显示“处理器”（[Apple 支持](https://support.apple.com/zh-cn/116943)）。Apple 芯片一般选文件名带 `arm64` / `aarch64` 的包，Intel 选 `x64` / `amd64`。文件名带 `universal` 的是通用包。V2rayU 和 ClashX Meta 的发布页没有说明芯片对应关系，见各自页面。

## 菜单栏还是完整窗口

- **菜单栏**：[ClashX Meta](ClashX-Meta)。切换配置、选节点、开关系统代理都在菜单栏里完成，适合不常改设置的人。
- **完整设置窗口**：[Clash Verge Rev](Clash-Verge-Rev)、[Sparkle](Sparkle)、[Clash Nyanpasu](Clash-Nyanpasu)、[FlClash](FlClash)、[Bettbox](Bettbox)、[Clash Mi](Clash-Mi)。适合需要管理多份订阅、写覆写、看日志的人。
- **其他内核**：[Karing](Karing)（sing-box 分支，兼容 Clash 配置但不是全部 Mihomo 扩展）、[V2rayU](V2rayU) 和 [v2rayN](v2rayN)（以分享链接订阅为主）。

## macOS 安装包对照

| 客户端 | macOS 安装包 | 系统要求（官方资料） |
|---|---|---|
| [Clash Verge Rev](Clash-Verge-Rev) | `x64.dmg` / `aarch64.dmg` | macOS 11+（README） |
| [Sparkle](Sparkle) | `x64.pkg` / `arm64.pkg` | macOS 13+ |
| [Clash Nyanpasu](Clash-Nyanpasu) | `x64.dmg` / `aarch64.dmg` | macOS 12.6+ |
| [FlClash](FlClash) | `macos-amd64.dmg` / `macos-arm64.dmg` | macOS 12+ |
| [Bettbox](Bettbox) | `macos-amd64.dmg` / `macos-arm64.dmg` | macOS 12+ |
| [Clash Mi](Clash-Mi) | `macos_universal.dmg` / `.pkg` | macOS 12+ |
| [Karing](Karing) | `macos_universal.dmg` / `.pkg` | macOS 12+ |
| [v2rayN](v2rayN) | `macos-64` / `macos-arm64`（dmg、zip） | macOS 13.6+ |
| [V2rayU](V2rayU) | `V2rayU-64.dmg` / `V2rayU-arm64.dmg`，未说明各对应哪种芯片 | 未写明 |
| [ClashX Meta](ClashX-Meta) | 单个 `ClashX.Meta.zip`，未标注架构 | 未写明 |

“未写明”表示官方资料中没有找到明确说明，不代表支持，也不代表不支持。

## 从旧版 ClashX 迁移

ClashX 的原仓库和 Releases 本次无法打开。迁移前：

1. 关闭 ClashX 的系统代理后再退出。
2. 在访达中选取“前往”>“前往文件夹”（[Apple 支持](https://support.apple.com/zh-cn/guide/mac-help/mchlp1236/mac)），输入 `~/.config/clash/`，备份其中的 YAML 文件。
3. 订阅链接到服务商后台重新复制。
4. 想继续用菜单栏，选 [ClashX Meta](ClashX-Meta)。它的默认配置目录是 `~/.config/clash.meta`，与 ClashX 的 `~/.config/clash` 不同，旧配置要手动复制过去；需要完整窗口，选 [Clash Verge Rev](Clash-Verge-Rev)。

换客户端是为了换到仍在维护的项目，不能保证旧版遇到的每个问题都会消失。详细步骤见 [ClashX 迁移说明](ClashX)。

## Mac 上常见的注意事项

- **同一时间只让一个客户端设置系统代理**。多个代理客户端同时运行，还可能出现端口占用。
- **首次打开被拦截**：先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。
- **TUN 需要授权**：启用 TUN 时系统可能要求授权，未授权时 TUN 不会生效。具体步骤以各客户端官方文档为准，例如 Bettbox 的 README 写明开启 TUN 时需要输入系统密码完成授权。

## 其他旧版与手机端

- 旧版桌面客户端：[Clash Verge](Clash-Verge)（原仓库已归档）、[Clash for Windows](Clash-for-Windows)。
- 手机是 Android 的话：[Clash Meta for Android](Clash-Meta-For-Android)、[Clash for Android](Clash-for-Android) 迁移、[Surfboard](Surfboard)、[v2rayNG](v2rayNG)。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
