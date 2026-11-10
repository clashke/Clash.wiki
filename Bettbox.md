# Bettbox macOS 安装与 TUN 授权

Bettbox 是多平台图形客户端，README 写明内核跟随 Mihomo 主线，macOS 需 12 及以上，支持 Intel 和 Apple 芯片，并对 macOS 安装和 TUN 授权有专门说明。

<img alt="Bettbox" src="https://github.com/user-attachments/assets/4d8f701a-394e-47fb-b003-9fce34068db7" />

## 选对安装包

- Apple 芯片：`macos-arm64.dmg`
- Intel：`macos-amd64.dmg`

从 [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases) 下载，打开 dmg 后拖进“应用程序”文件夹。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

Bettbox README 对 macOS 首次安装也给了同样的两种方式：右键点按应用选择“打开”，或在“系统设置 → 隐私与安全性”中点按“仍要打开”。

## TUN 授权

README 写明：macOS / Linux 开启 TUN 虚拟网卡时，需要在系统提示时输入系统密码完成授权。没有授权时 TUN 不会生效。仍有问题时，先确认后台没有其他代理工具占用端口，再按 README“常见问题”附上 Debug 日志反馈。

## 导入订阅

Bettbox 读取 Mihomo 能解析的 Clash 格式配置。README“常见问题”的建议是：导入失败时，先到服务商后台重置订阅链接再导入；仍异常时向服务商核对节点格式。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Bettbox 界面截图 1](https://github.com/user-attachments/assets/b95dff27-fd12-429c-9dc4-e1a32e28b183)

![Bettbox 界面截图 2](https://github.com/user-attachments/assets/ce39424d-2e4e-4a11-a277-e60fc184aa95)

![Bettbox 界面截图 3](https://github.com/user-attachments/assets/be468b0e-f3e9-449c-a740-062a6e62d3a7)

![Bettbox 界面截图 4](https://github.com/user-attachments/assets/6e17cf4d-3765-4f1a-8938-ceca303aaef3)

![Bettbox 界面截图 5](https://github.com/user-attachments/assets/8f53433c-ee9c-44fd-8a8b-8248b27f56e1)

![Bettbox 界面截图 6](https://github.com/user-attachments/assets/337a8081-e7ac-439e-be7b-f93d0ebc3c3e)

![Bettbox 界面截图 7](https://github.com/user-attachments/assets/030beccd-a7a5-4d33-b9fc-8530b3dfe507)

## 官方来源

- [Bettbox GitHub 项目](https://github.com/appshubcc/Bettbox)
- [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox README](https://raw.githubusercontent.com/appshubcc/Bettbox/main/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getbettbox.org 的 Bettbox 下载页](https://getbettbox.org/bettbox-download/)：第三方站点，非项目官方。
- [getbettbox.org 首页](https://getbettbox.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [FlClash macOS 安装](FlClash)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
