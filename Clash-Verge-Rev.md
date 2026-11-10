# Clash Verge Rev macOS 安装：Intel 与 Apple 芯片安装包、系统代理与 TUN

Clash Verge Rev 是一个完整设置窗口的图形客户端，在 macOS 上用来管理订阅、覆写、查看日志，比菜单栏客户端更方便。README 写明 macOS 需 11 或更高版本，Release 为 Intel 和 Apple 芯片分别提供 dmg 安装包。

<img alt="Clash Verge Rev" src="https://github.com/user-attachments/assets/5d8100f8-8c47-4f00-b08e-2cf3ff0aff34" />

## 选对安装包

1. 打开苹果菜单 →“关于本机”。Apple 支持文档说明：Apple 芯片的 Mac 显示“芯片”和芯片名称，Intel 的 Mac 显示“处理器”和 Intel 处理器名称（[Apple 支持](https://support.apple.com/zh-cn/116943)）。
2. 在 [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) 中，Apple 芯片下载 `aarch64.dmg`，Intel 下载 `x64.dmg`。Release 里名称相近的 `.app.tar.gz` 等文件，官方资料本次未说明用途，手动安装只用 dmg。
3. 打开 dmg，把应用拖进“应用程序”文件夹。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 设置要点

- **订阅**：按官方订阅文档，远程订阅粘贴链接导入，本地配置可以新建或拖入。
- **系统代理**：官方快速入门说明，系统代理修改 macOS 的代理设置，能覆盖大部分遵循系统代理的应用。
- **TUN**：用虚拟网卡接管不遵循系统代理的程序。启用前先看官方文档对服务模式和权限的说明。

## 与菜单栏客户端同时安装

可以和 [ClashX Meta](ClashX-Meta) 同时安装，但不要同时开启两者的系统代理。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Verge Rev 界面截图 1](https://github.com/user-attachments/assets/6bd22617-c804-464c-b4c2-9c7c9ecfd2be)

![Clash Verge Rev 界面截图 2](https://github.com/user-attachments/assets/8cee83c4-785d-415d-b72e-29897f8fc66d)

![Clash Verge Rev 界面截图 3](https://github.com/user-attachments/assets/5a9b6775-f278-4d49-b357-fb978f7527cb)

![Clash Verge Rev 界面截图 4](https://github.com/user-attachments/assets/ed4e32d6-2168-4189-9f39-c1a344920025)

![Clash Verge Rev 界面截图 5](https://github.com/user-attachments/assets/ed011679-9dbf-4d4b-9ccc-4e3407261e05)

## 官方来源

- [Clash Verge Rev GitHub 项目与 README](https://github.com/clash-verge-rev/clash-verge-rev)
- [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
- [Clash Verge Rev 官方文档：快速入门](https://www.clashverge.dev/guide/quickstart.html)
- [Clash Verge Rev 官方文档：订阅](https://www.clashverge.dev/guide/profile.html)
- [Clash Verge Rev 官方 Windows 常见问题](https://clash-verge-rev.github.io/faq/windows.html)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashvergerev.org 的 Clash Verge Rev 下载页](https://clashvergerev.org/clash-verge-rev-download/)：第三方站点，非项目官方。
- [clashvergerev.org 首页](https://clashvergerev.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [ClashX Meta 菜单栏设置](ClashX-Meta)
- [Clash Verge 原版迁移](Clash-Verge)
- [Sparkle macOS 安装](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
