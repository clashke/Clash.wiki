# V2rayU macOS 安装：两个 dmg、导入与日志

V2rayU 是 macOS 客户端（yanue/V2rayU）。README 写明基于 v2ray 项目，支持 vmess、vless、ss、ssr 等协议。v5.4.0 的发布说明加入了概览页、sing-box 连接页、应用内日志、ZIP 备份与恢复，以及 `clash://` / `sing-box://` / `v2rayu://` 一键导入。README 的描述较早，与新版差别较大，本页以 v5.4.0 发布说明为主。

<img alt="V2rayU" src="https://github.com/user-attachments/assets/62c11557-e952-48e8-aa04-362e4d8586ba" />

## 安装包：芯片对应关系未公开

v5.4.0 提供 `V2rayU-64.dmg` 和 `V2rayU-arm64.dmg` 两个安装包。发布说明和 README 都没有写明它们分别对应 Intel 还是 Apple 芯片，也没有写最低 macOS 版本，本页不凭文件名推断，两项都记为未知。不确定时，先到项目的发布说明或 Issues 中确认再下载。

从 [V2rayU GitHub Releases](https://github.com/yanue/V2rayU/releases) 下载。`V2rayU-dSYM.zip` 是调试符号文件，不是安装包。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 导入与日志

- README 列出二维码、剪贴板、本地文件和 URL 导入，以及 v2ray / ss / ssr 订阅；v5.4.0 增加了一键导入，导入前会确认。
- 能接收 `clash://` 导入，不等于完整兼容 Clash 的策略组和规则。依赖规则分流时，可以改用 [ClashX Meta](ClashX-Meta) 或 [Clash Verge Rev](Clash-Verge-Rev)。
- v5.4.0 可以在应用内查看核心、TUN 和 App 日志，失败时先看对应日志。

网上旧版教程里的配置路径、删除偏好设置文件或关闭 Gatekeeper 的命令，不要当作新版通用步骤。

## 官方来源

- [V2rayU GitHub 项目](https://github.com/yanue/V2rayU)
- [V2rayU GitHub Releases](https://github.com/yanue/V2rayU/releases)
- [V2rayU README](https://raw.githubusercontent.com/yanue/V2rayU/master/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayu.org 的 V2rayU 下载页](https://v2rayu.org/v2rayu-download/)：第三方站点，非项目官方。
- [v2rayu.org 首页](https://v2rayu.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayN macOS 安装](v2rayN)
- [ClashX Meta 菜单栏设置](ClashX-Meta)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
