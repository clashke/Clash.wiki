# Clash Verge（原版）在 macOS 上的迁移说明

Clash Verge 原版的 GitHub 仓库已归档为只读（横幅标注 2023-11-03），最后一个 Release 是 v1.3.8。README 写明 macOS 11+ 的二进制支持 Intel 和 Arm，v1.3.8 也为两者分别提供了 dmg。在 Mac 上继续使用旧版前，先了解迁移方式。

<img alt="Clash Verge" src="https://github.com/user-attachments/assets/de431d92-7dd7-4026-8a1b-389c93f76ec7" />

## Mac 上的迁移步骤

1. 在原版中记下使用中的订阅，以及 Merge / Script 增强配置的内容。
2. 关闭原版的系统代理后退出。
3. 根据芯片下载 [Clash Verge Rev](Clash-Verge-Rev) 的对应安装包（Apple 芯片 `aarch64.dmg`，Intel `x64.dmg`）。
4. 两个应用的名称相近，安装前确认“应用程序”中保留的是哪一个，避免误删或误开。
5. 在新客户端中导入订阅、确认可用后，再对照官方文档重新设置覆写。

## 不要期待的事

迁移是为了换到仍在维护的项目，不代表原版遇到过的每个问题都会自动解决。迁移后有问题，按新客户端的日志和官方文档排查。

## 想保留菜单栏操作

可以改用 [ClashX Meta](ClashX-Meta)。

## 界面截图

以下是旧版界面截图，仅供迁移时对照。截图对应的版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Verge 界面截图 1](https://github.com/user-attachments/assets/94a904d4-a90b-4c6d-8aee-16206224cb4c)

![Clash Verge 界面截图 2](https://github.com/user-attachments/assets/69fa14b0-be64-4347-9347-9418004ad37b)

![Clash Verge 界面截图 3](https://github.com/user-attachments/assets/7fac575d-1c4c-4adf-8d5d-b0fb6bffe2e0)

![Clash Verge 界面截图 4](https://github.com/user-attachments/assets/8a226f1f-adac-4a6c-b972-dd7e4d686c35)

![Clash Verge 界面截图 5](https://github.com/user-attachments/assets/2760c082-7bea-4693-ba6d-b993bfe3c941)

## 官方来源

- [Clash Verge 原项目（已归档）](https://github.com/zzzgydi/clash-verge)
- [Clash Verge 原 Releases](https://github.com/zzzgydi/clash-verge/releases)
- [Clash Verge 原 README](https://raw.githubusercontent.com/zzzgydi/clash-verge/main/README.md)
- [Clash Verge 原使用指南（项目 Wiki）](https://github.com/zzzgydi/clash-verge/wiki/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashverge.org 上标为“GitHub 下载”的页面](https://clashverge.org/clash-verge-github/)：第三方站点，不是 github.com，也不是原项目发布页。
- [clashverge.org 的 Clash Verge 下载页](https://clashverge.org/clash-verge-download/)：第三方站点，非项目官方。
- [clashverge.org 首页](https://clashverge.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)
- [ClashX Meta 菜单栏设置](ClashX-Meta)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
