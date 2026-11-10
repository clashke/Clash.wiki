# Clash Mi macOS 安装：通用安装包与 TUN 权限

Clash Mi 是 KaringX 团队开发的 Mihomo 内核客户端，README 写明 macOS 12 及以上，唯一官网是 clashmi.app。它的 macOS 安装包是通用包，Intel 和 Apple 芯片使用同一个文件。

<img alt="Clash Mi" src="https://github.com/user-attachments/assets/d97332ed-b157-4e25-9ab5-4a0e11cdb9d4" />

## 安装

1. 在 [Clash Mi GitHub Releases](https://github.com/KaringX/clashmi/releases) 或官网下载页获取 `macos_universal.dmg` 或 `macos_universal.pkg`。
2. `.dmg`：打开后拖进“应用程序”；`.pkg`：双击按安装器提示完成。两者选一个即可。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 导入前注意

官方 FAQ 写明它只支持 Clash 订阅（扩展名 .yml 或 .yaml），不支持 sing-box、v2ray 等其他订阅。订阅来自服务商时，FAQ 建议在“应用设置”的 UserAgent 项中设置合适的 UserAgent。

## 连接后没有代理

FAQ 说明全局模式下 GLOBAL 组默认是直连，需要到“代理 → GLOBAL”中改选节点。FAQ 还提到，部分 Mac 需要给 Clash Mi 开启“完全磁盘访问权限”，具体情形以 FAQ 为准。

同一团队的 [Karing](Karing) 也有 macOS 通用包，但它基于 sing-box，配置兼容范围不同。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Mi 界面截图 1](https://github.com/user-attachments/assets/16483260-7a93-4739-80bf-7648f8fb5b37)

![Clash Mi 界面截图 2](https://github.com/user-attachments/assets/2254f2b8-7dda-4dde-805d-b6bb473d747a)

![Clash Mi 界面截图 3](https://github.com/user-attachments/assets/89df3ded-3459-4276-8555-c779ec12c2b5)

![Clash Mi 界面截图 4](https://github.com/user-attachments/assets/5e81f63f-b07d-4bb4-82f8-299abf6c8dbf)

![Clash Mi 界面截图 5](https://github.com/user-attachments/assets/e5fbc84f-23ab-4973-8641-529c078a413c)

![Clash Mi 界面截图 6](https://github.com/user-attachments/assets/2de53bd9-15af-4a3e-ab61-ede8ef60cc37)

![Clash Mi 界面截图 7](https://github.com/user-attachments/assets/7a5a2c6c-7174-466a-b74d-b7f69bc000e1)

![Clash Mi 界面截图 8](https://github.com/user-attachments/assets/cf23b3b1-b19e-4994-8091-58072327c076)

## 官方来源

- [Clash Mi GitHub 项目](https://github.com/KaringX/clashmi)
- [Clash Mi GitHub Releases](https://github.com/KaringX/clashmi/releases)
- [Clash Mi 官网（README 指明的唯一官网）](https://clashmi.app)
- [Clash Mi GitHub README](https://github.com/KaringX/clashmi)
- [Clash Mi 官网下载页](https://clashmi.app/download)
- [Clash Mi 官方 FAQ](https://clashmi.app/guide/faq)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clash-mi.org 的 Clash Mi 下载页](https://clash-mi.org/clash-mi-download/)：第三方站点，非项目官方。
- [clash-mi.org 首页](https://clash-mi.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Karing macOS 安装](Karing)
- [ClashX Meta 菜单栏设置](ClashX-Meta)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
