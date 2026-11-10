# Clash Nyanpasu macOS 安装：芯片对应的 dmg 与 2.0 服务设置

Clash Nyanpasu 官方文档写明 macOS 12.6 及以上，Release 为 Intel 和 Apple 芯片分别提供 dmg。当前是 2.0 版本，官方文档写明 1.6.x 及更早版本已归档、不再受支持，网上 1.x 的操作步骤不要照搬。

<img alt="Clash Nyanpasu" src="https://github.com/user-attachments/assets/3ecc2c47-aba9-4fb6-b956-ac156ca0bd3a" />

## 选对安装包

- Apple 芯片：`Clash.Nyanpasu_<版本>_aarch64.dmg`
- Intel：`Clash.Nyanpasu_<版本>_x64.dmg`

在 [Clash Nyanpasu GitHub Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases) 下载。官方安装文档说明 `aarch64` 指 64 位 Arm 版本（包括 Apple 芯片），`x64` 指 64 位 Intel / AMD 版本。Release 里另有 `.app.tar.gz` 文件，手动安装用 dmg 即可。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 2.0 的设置

- **服务模式与权限**：以 2.0 官方文档为准，不要照搬网上 1.x 的手动提权命令。
- **核心**：支持多核心管理，配置兼容性取决于选用的核心。
- **订阅**：支持 Remote、Local、Linked file。

## 排障顺序

官方排障文档建议依次检查：当前配置、核心状态、日志中的第一条错误、核心兼容性，最后才是节点和规则。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Nyanpasu 界面截图 1](https://github.com/user-attachments/assets/5c2ed495-3319-4fba-97e7-51582f34a15e)

![Clash Nyanpasu 界面截图 2](https://github.com/user-attachments/assets/4b50bc7d-3b4b-4d2f-abda-80180aa0dde3)

![Clash Nyanpasu 界面截图 3](https://github.com/user-attachments/assets/168fa270-c2dc-46ba-9248-bc47569db3ab)

![Clash Nyanpasu 界面截图 4](https://github.com/user-attachments/assets/ec23a241-cd46-4682-b6f3-05040575653a)

![Clash Nyanpasu 界面截图 5](https://github.com/user-attachments/assets/ce0f4afb-fbf6-4476-8e93-b20ff126da43)

## 官方来源

- [Clash Nyanpasu GitHub 项目](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu GitHub Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 官方安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 官方配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 官方排障文档](https://nyanpasu.org/tutorial/troubleshooting/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashnyanpasu.org 的 Clash Nyanpasu 下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)：第三方站点，非项目官方。
- [clashnyanpasu.org 首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)
- [Sparkle macOS 安装](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
