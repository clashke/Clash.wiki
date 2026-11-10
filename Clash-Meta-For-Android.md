# Clash Meta for Android：Mac 用户在 Android 手机上导入同一订阅

Clash Meta for Android 只有 Android 版本，没有 macOS 版。本页写给电脑用 Mac 客户端（如 ClashX Meta、Clash Verge Rev）、手机用 Android 的情况：同一条订阅怎么在手机上再导入一次，以及哪些设置不能从 Mac 直接搬过去。

<img alt="Clash Meta for Android" src="https://github.com/user-attachments/assets/35578d4c-ff0c-40d9-adaf-230620177c6d" />

## 订阅可以共用，设置要分别做

- 订阅链接：从服务商后台复制，在手机上作为新订阅导入。两端都使用 Mihomo（Clash Meta）内核，Clash 格式订阅一般可以两边共用。
- Mac 上的覆写、规则修改、端口设置都存在 Mac 本地，不会同步到手机，需要在手机上另外设置。
- 不要把订阅链接发到公开聊天里传给自己，可以用自己的私密渠道传。

## 手机上的步骤

1. 从 [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) 下载 APK。大多数手机选 `arm64-v8a`，不确定时选 `universal`。README 写明最低 Android 5.0。
2. 导入订阅：在应用内粘贴链接，或通过服务商面板的一键导入（README 列出 `clash://install-config?url=` 与 `clashmeta://install-config?url=`）。
3. 首次连接时 Android 会显示“连接请求”对话框，确认后应用才能作为 VPN 运行（[Android 开发者文档](https://developer.android.com/develop/connectivity/vpn)）。

## 和 Mac 的区别

Android 上不是“系统代理”开关，而是通过系统的 VPN 服务接管流量。Mac 教程里的系统代理、TUN 授权步骤不适用于手机。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Meta for Android 界面截图 1](https://github.com/user-attachments/assets/15b4737a-0656-42d2-8874-930e2359e6c1)

![Clash Meta for Android 界面截图 2](https://github.com/user-attachments/assets/57d20201-6697-4a09-bcc7-0e887924c8ba)

![Clash Meta for Android 界面截图 3](https://github.com/user-attachments/assets/c99e5512-d315-47fb-9c1c-76b6a421504b)

![Clash Meta for Android 界面截图 4](https://github.com/user-attachments/assets/90ceb22c-e5e0-48ca-a7c0-441e9e669c04)

![Clash Meta for Android 界面截图 5](https://github.com/user-attachments/assets/ac3686bd-49c2-48ad-b4a4-3985bf39378a)

![Clash Meta for Android 界面截图 6](https://github.com/user-attachments/assets/00a27ae1-7906-46fc-81f7-729d9d3fbcb1)

![Clash Meta for Android 界面截图 7](https://github.com/user-attachments/assets/1fffb0e8-ec1b-439f-9712-c2063e04af62)

![Clash Meta for Android 界面截图 8](https://github.com/user-attachments/assets/c3ec2e32-183f-4152-a34f-5a6eea87e09e)

![Clash Meta for Android 界面截图 9](https://github.com/user-attachments/assets/740535cd-5bb4-4056-8f76-bb4ecbf1bde9)

## 官方来源

- [Clash Meta for Android GitHub 项目](https://github.com/MetaCubeX/ClashMetaForAndroid)
- [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- [Clash Meta for Android README](https://raw.githubusercontent.com/MetaCubeX/ClashMetaForAndroid/main/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashmetaforandroid.org 的 Clash Meta for Android 下载页](https://clashmetaforandroid.org/clash-meta-for-android-download/)：第三方站点，非项目官方。
- [clashmetaforandroid.org 首页](https://clashmetaforandroid.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [ClashX Meta 菜单栏设置](ClashX-Meta)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
