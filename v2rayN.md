# v2rayN macOS 安装：Intel 与 Apple 芯片安装包

v2rayN 不只有 Windows 版，README 写明支持 Windows、Linux 和 macOS。官方 Wiki《发布文件介绍》写明 macOS 需 13.6 及以上，Release 为 Intel 和 Apple 芯片分别提供 dmg 和 zip。它在 Mac 上是完整窗口应用，订阅以协议分享链接为主。

<img alt="v2rayN" src="https://github.com/user-attachments/assets/e2593d4a-35c1-42da-ba02-7ff493d9317d" />

## 选对安装包

- Apple 芯片：`v2rayN-macos-arm64.dmg`（或 `.zip`）
- Intel：`v2rayN-macos-64.dmg`（或 `.zip`）

从 [v2rayN GitHub Releases](https://github.com/2dust/v2rayN/releases) 下载。每个文件附带 `.sig` GPG 签名，发布页提供 `v2rayN-public-key.asc` 公钥，README 的“GPG 签名校验”部分给出了公钥指纹和校验方法。

官方《发布文件介绍》说明 macOS 的 dmg 未签名，打开时可能提示“已损坏”，并给出了处理方法。按官方 Wiki 处理前，先确认文件来自官方 Releases 且签名校验通过：Apple 的说明是，“已损坏”也可能表示软件被修改。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 设置要点

- **订阅**：协议分享链接或它的内部格式，见官方《订阅说明》。Clash YAML 订阅更适合用 Mac 上的 Clash 客户端，例如 [Clash Verge Rev](Clash-Verge-Rev)。
- **系统代理与路由**：官方文档说明这是两层设置，系统代理决定流量是否进入 v2rayN，路由决定核心怎么转发。
- **日志**：官方 FAQ 区分 GUI 日志和核心日志。

Mac 上已有 [V2rayU](V2rayU) 时，不要两个同时开启系统代理。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayN 界面截图 1](https://github.com/user-attachments/assets/73396236-4d9a-4ab8-bcb2-de5c95d46333)

![v2rayN 界面截图 2](https://github.com/user-attachments/assets/9904d97d-1345-4a5b-b8c0-71d79dd5f520)

![v2rayN 界面截图 3](https://github.com/user-attachments/assets/5b45cd20-cd86-4c6c-8ea8-c9947602ddb2)

![v2rayN 界面截图 4](https://github.com/user-attachments/assets/68667eb2-cf8b-463f-adca-9c2055a76a34)

![v2rayN 界面截图 5](https://github.com/user-attachments/assets/e002b677-b9c4-4719-afb7-543ae4b866db)

![v2rayN 界面截图 6](https://github.com/user-attachments/assets/99c87fe3-fb8d-4221-9335-77e4d00d5759)

![v2rayN 界面截图 7](https://github.com/user-attachments/assets/179264d4-640f-46ad-9467-a89c85e67de3)

![v2rayN 界面截图 8](https://github.com/user-attachments/assets/c7750c0d-52c2-4b0b-ad04-e115eecb496b)

## 官方来源

- [v2rayN GitHub 项目](https://github.com/2dust/v2rayN)
- [v2rayN GitHub Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki：发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 官方 Wiki：订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 官方 Wiki：系统代理与路由](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN 官方 Wiki：FAQ](https://github.com/2dust/v2rayN/wiki/Faq)
- [v2rayN 官方 Wiki：支持的核心列表](https://github.com/2dust/v2rayN/wiki/List-of-supported-cores)
- [v2rayN README（含“GPG 签名校验”与公钥指纹）](https://github.com/2dust/v2rayN#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayn.org 的 v2rayN 下载页](https://v2rayn.org/v2rayn-download/)：第三方站点，非项目官方。
- [v2rayn.org 首页](https://v2rayn.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [V2rayU macOS 安装](V2rayU)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
