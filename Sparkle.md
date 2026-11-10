# Sparkle macOS 安装：Intel 与 Apple 芯片 pkg 安装包

Sparkle（xishang0128/sparkle）是基于 Electron 的 Mihomo 图形客户端，1.26.10 的发布说明写明 macOS 13 及以上，支持 Intel 和 Apple 芯片。macOS 安装包是 `.pkg`，不是 dmg。

<img alt="Sparkle" src="https://github.com/user-attachments/assets/7a1a080d-4ed5-4230-bab3-cf625b5a6765" />

## 安装

1. 在 [Sparkle GitHub Releases](https://github.com/xishang0128/sparkle/releases) 下载：Apple 芯片用 `sparkle-macos-<版本>-arm64.pkg`，Intel 用 `sparkle-macos-<版本>-x64.pkg`。
2. 双击 pkg，按安装器提示完成。
3. 不要和 macOS 上其他名为 Sparkle 的软件或更新框架混淆。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 设置要点

- README 列出内置稳定版和预览版 Mihomo 内核、覆写、Sub-Store 和 WebDAV。
- README 写着“无需服务模式的 Tun”，而 1.26.10 的发布说明又涉及服务的重启等改动。启用 TUN 时以当前版本的提示为准。
- 只要求系统代理时，不必开启 TUN。

## 和其他客户端共存

在 Mac 上同时装有 [ClashX Meta](ClashX-Meta) 或 [Clash Verge Rev](Clash-Verge-Rev) 时，同一时间只让一个客户端设置系统代理。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Sparkle 界面截图 1](https://github.com/user-attachments/assets/699d3817-0a7c-4be3-8106-09ce6c65edb6)

![Sparkle 界面截图 2](https://github.com/user-attachments/assets/2411f255-c1df-4cb9-8e61-1156e729eb84)

![Sparkle 界面截图 3](https://github.com/user-attachments/assets/05102416-5272-469f-a005-d90c7b86fc9b)

![Sparkle 界面截图 4](https://github.com/user-attachments/assets/44ac0a54-c67e-4126-8ff2-c9e71996345d)

![Sparkle 界面截图 5](https://github.com/user-attachments/assets/81e2331c-c4e2-40dd-a634-ef50e5fac610)

## 官方来源

- [Sparkle GitHub 项目](https://github.com/xishang0128/sparkle)
- [Sparkle GitHub Releases](https://github.com/xishang0128/sparkle/releases)
- [Sparkle README](https://raw.githubusercontent.com/xishang0128/sparkle/master/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getsparkle.org 的 Sparkle 下载页](https://getsparkle.org/sparkle-download/)：第三方站点，非项目官方。
- [getsparkle.org 首页](https://getsparkle.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)
- [Clash Nyanpasu macOS 安装](Clash-Nyanpasu)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
