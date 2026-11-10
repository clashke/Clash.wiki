# v2rayNG（Android）：与 Mac 上的 V2rayU、v2rayN 搭配使用

v2rayNG 只有 Android 版本，使用 Xray / v2fly 内核和分享链接类订阅。Mac 上使用同类订阅的客户端有 V2rayU 和 v2rayN（同一开发者 2dust 的桌面版）。本页说明两端搭配时要注意什么。

<img alt="v2rayNG" src="https://github.com/user-attachments/assets/9e2443ce-5d06-41bc-b611-26a7112fe601" />

## 订阅共用

- 服务商提供的通用订阅（分享链接列表）可以同时用于 v2rayNG 和 Mac 上的 [v2rayN](v2rayN) 或 [V2rayU](V2rayU)。
- Clash YAML 订阅不属于 v2rayNG 的标准导入格式。如果 Mac 上用的是 Clash 客户端，手机上可以改用 [Clash Meta for Android](Clash-Meta-For-Android)。

## 手机上安装

从 [v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases) 下载 APK。官方 Wiki 写明 `arm64-v8a` 是大多数手机的首选，不确定时选 `universal`。每个 APK 附带 `.sig` 签名文件。

## 路由规则不会同步

v2rayNG 的路由依赖 geoip / geosite 数据文件（README 说明位于 `Android/data/com.v2ray.ang/files/assets`，可在应用内下载更新），Mac 端的路由设置不会同步到手机，需要分别设置。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayNG 界面截图 1](https://github.com/user-attachments/assets/63839167-791f-4176-9f53-64ac96727013)

![v2rayNG 界面截图 2](https://github.com/user-attachments/assets/671df856-8af1-4a08-9032-da5ac8c28efd)

![v2rayNG 界面截图 3](https://github.com/user-attachments/assets/1992cd0f-aac7-4324-97ca-9896114d6602)

![v2rayNG 界面截图 4](https://github.com/user-attachments/assets/17a79bf4-61b8-41cc-826a-ff78619350cd)

![v2rayNG 界面截图 5](https://github.com/user-attachments/assets/1ed7faa3-bcb4-441a-81a7-5f2148abb40e)

![v2rayNG 界面截图 6](https://github.com/user-attachments/assets/911134eb-88a1-43d7-9079-7d6c5808c5cf)

![v2rayNG 界面截图 7](https://github.com/user-attachments/assets/6459c0b7-361a-4172-a062-ce67d0dc6ed8)

## 官方来源

- [v2rayNG GitHub 项目](https://github.com/2dust/v2rayNG)
- [v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG README](https://raw.githubusercontent.com/2dust/v2rayNG/master/README.md)
- [v2rayNG 官方 Wiki：Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayng.org 的 v2rayNG 下载页](https://v2rayng.org/v2rayng-download/)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayN macOS 安装](v2rayN)
- [V2rayU macOS 安装](V2rayU)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
