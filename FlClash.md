# FlClash macOS 安装与基本设置

FlClash 是基于 mihomo 内核的多平台客户端，README 写明 macOS 12 及以上，提供 Apple 芯片和 Intel 两种 dmg。它在 macOS 上是完整窗口应用，适合手机上也用 FlClash、希望两端界面相近的人；不过订阅和设置不会自动同步，每台设备要分别导入。

<img alt="FlClash" src="https://github.com/user-attachments/assets/c774a7e4-a2fe-40a5-b5d2-86d5c01cb306" />

## 选对安装包

- Apple 芯片：`macos-arm64.dmg`
- Intel：`macos-amd64.dmg`

在 [FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases) 下载，打开 dmg 后拖进“应用程序”文件夹。README 另给出 Homebrew 安装方式，命令以 README 为准。Release 附带 `SHA256SUMS`，列出各文件的 SHA-256 值，可用于核对下载文件。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 基本设置

- **订阅**：README 写明配置可以来自订阅链接或本地文件。
- **系统代理与 TUN**：两个独立开关；TUN 接管不遵循系统代理的程序，启用时 macOS 可能要求授权。
- **日志**：连接不上时先看日志。
- **备份**：README 写明可以通过 WebDAV 或本地文件备份与恢复。

官网说明 0.9.0 之后部分覆写和配置流程有变化，旧教程里的入口名称可能对不上。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![FlClash 界面截图 1](https://github.com/user-attachments/assets/73c817ee-cb7b-443b-92e3-c957aaf13da0)

![FlClash 界面截图 2](https://github.com/user-attachments/assets/f36e3f03-263e-4f2c-abdf-9267ea3394cc)

![FlClash 界面截图 3](https://github.com/user-attachments/assets/0c95dbef-a107-407e-bf51-519980be968e)

![FlClash 界面截图 4](https://github.com/user-attachments/assets/27238f55-9db6-4a6f-9271-80a287a597a0)

![FlClash 界面截图 5](https://github.com/user-attachments/assets/a1b73bcc-220e-4cfd-870f-51da65bc37dc)

![FlClash 界面截图 6](https://github.com/user-attachments/assets/2c9f9240-2236-46cc-b343-4646db379dbd)

## 官方来源

- [FlClash GitHub 项目](https://github.com/chen08209/FlClash)
- [FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 项目官网（GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getflclash.org 的 FlClash 下载页](https://getflclash.org/flclash-download/)：第三方站点，非项目官方。
- [getflclash.org 首页](https://getflclash.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)
- [Bettbox macOS 安装](Bettbox)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
