# Karing macOS 安装：通用安装包与 Clash 配置导入

Karing 基于 sing-box 分支内核，官方写明 macOS 12 及以上，同时支持 iOS 15+ 和 tvOS 17+。官方说明它兼容 Clash 配置和部分 clash.meta 字段，所以在 Mac 上可以导入 Clash 订阅，但不是全部 Mihomo 扩展都可用。

<img alt="Karing" src="https://github.com/user-attachments/assets/ca9b95b7-d329-4b5a-8060-f5284fb90396" />

## 安装

- 在 [Karing GitHub Releases](https://github.com/KaringX/karing/releases) 下载 `macos_universal.dmg` 或 `macos_universal.pkg`，Intel 与 Apple 芯片通用。
- 官网是 karing.app；官方 FAQ 写明官方下载渠道只有 App Store 和 GitHub Releases。getkaring.org 不是项目指向的官网。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 设置

官方入门的顺序是：添加配置 → 选择服务器 → 连接。iPhone 或 Apple TV 也在用 Karing 时，入门文档的 tvOS 方式是用手机上的 Karing 扫描 Apple TV 上 Karing 显示的二维码（[Karing 快速入门](https://karing.app/quickstart/)）。

## 导入失败

官方 FAQ 按错误类型分别说明：例如 `Connection reset by peer` / `Connection refused` 多数是订阅请求被拦截，HTTP 404 表示订阅不存在，可以更换订阅链接或 UserAgent 后重试。在 Mac 上如果提示端口被占用，先退出其他代理客户端，例如 [ClashX Meta](ClashX-Meta) 或 [V2rayU](V2rayU)。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Karing 界面截图 1](https://github.com/user-attachments/assets/941033f3-35c7-4d0e-acb7-50aaf7264d5a)

![Karing 界面截图 2](https://github.com/user-attachments/assets/c889b1b0-7cab-4095-af7e-dc40c4bd08e4)

![Karing 界面截图 3](https://github.com/user-attachments/assets/917bdb37-b5e5-41ff-a9b6-f563b3071d74)

![Karing 界面截图 4](https://github.com/user-attachments/assets/c5f340b1-65d0-4196-b987-2ae6ec705cb9)

![Karing 界面截图 5](https://github.com/user-attachments/assets/b4fda614-4a71-465e-b6eb-269866edfa0d)

## 官方来源

- [Karing GitHub 项目](https://github.com/KaringX/karing)
- [Karing GitHub Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 官方入门](https://karing.app/en/quickstart/)
- [Karing 官方 FAQ](https://karing.app/en/faq/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getkaring.org 的 Karing 下载页](https://getkaring.org/karing-download/)：第三方站点，非项目官方。
- [getkaring.org 首页](https://getkaring.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Mi macOS 安装](Clash-Mi)
- [V2rayU macOS 安装](V2rayU)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
