# Surfboard（Android）：与 Mac 上 Clash 客户端的配置格式区别

Surfboard 只有 Android 版本，没有 macOS 版，使用 Surge 配置格式。如果你在 Mac 上用 Clash 客户端、在 Android 上用 Surfboard，两边需要不同格式的订阅，不能直接共用同一份 Clash YAML。

<img alt="Surfboard" src="https://github.com/user-attachments/assets/f9deefda-08b8-45b6-bc00-8aa91e83c239" />

## 两边分别要什么格式

| 设备 | 客户端 | 需要的订阅格式 |
|---|---|---|
| Mac | [ClashX Meta](ClashX-Meta) / [Clash Verge Rev](Clash-Verge-Rev) | Clash / Mihomo YAML |
| Android | Surfboard | Surge 格式 |

服务商后台通常会分别提供两种导出。如果只有 Clash 订阅，Android 上可以改用 [Clash Meta for Android](Clash-Meta-For-Android)，两端就能用同一条订阅。

## Surfboard 的更新地址

官方格式文档说明配置通过 `#!MANAGED-CONFIG` 声明更新地址。如果配置是在 Mac 上用转换工具生成的，这个地址可能写成了本机地址，手机就无法更新。

## 获取渠道

官方手册是 getsurfboard.com，安装页列出 GitHub Release、Telegram 频道和 APKPure。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Surfboard 界面截图 1](https://github.com/user-attachments/assets/51146225-bcef-46fb-b792-b2b80c7e44c8)

![Surfboard 界面截图 2](https://github.com/user-attachments/assets/def3d331-77fc-4a06-a0bf-1b49788415e4)

![Surfboard 界面截图 3](https://github.com/user-attachments/assets/15f675f6-3496-4bad-91d6-5d99d9fb652a)

![Surfboard 界面截图 4](https://github.com/user-attachments/assets/c3c4f915-43ef-4306-a4e5-25ab0d1848d6)

![Surfboard 界面截图 5](https://github.com/user-attachments/assets/fba06559-c788-4f52-a585-4d77c67e3a59)

![Surfboard 界面截图 6](https://github.com/user-attachments/assets/313345e6-a0fd-4a6f-87f6-82393f8f4718)

## 官方来源

- [Surfboard GitHub 项目](https://github.com/getsurfboard/surfboard)
- [Surfboard GitHub Releases](https://github.com/getsurfboard/surfboard/releases)
- [Surfboard 官方手册](https://getsurfboard.com/)
- [Surfboard 官方安装说明](https://getsurfboard.com/docs/installation)
- [Surfboard 官方配置格式说明](https://getsurfboard.com/docs/profile-format/overview/)
- [Surfboard 官方 FAQ](https://getsurfboard.com/docs/faq)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getsurfboard.org 的 Surfboard 下载页](https://getsurfboard.org/surfboard-download/)：第三方站点，非项目官方。
- [getsurfboard.org 首页](https://getsurfboard.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 手机端导入](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
