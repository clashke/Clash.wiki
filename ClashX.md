# ClashX 迁移到 ClashX Meta 或 Clash Verge Rev（macOS）

ClashX 是 macOS 上较早的菜单栏 Clash 客户端。它的原 GitHub 仓库和 Releases 本次（2026-11-06，太平洋时间）都无法打开，本页不据此写停更日期，也不推测它在新版 macOS 或 Apple 芯片上的表现。换客户端是为了继续获得维护，不能保证旧问题一定消失。

<img alt="ClashX" src="https://github.com/user-attachments/assets/bebe10f0-0fad-4d3c-a41a-1ce57c35c3fd" />

## 备份

1. 退出 ClashX 前先关闭“设置为系统代理”，避免退出后系统代理残留导致无法上网。
2. 在访达中选取“前往”>“前往文件夹”（[Apple 支持](https://support.apple.com/zh-cn/guide/mac-help/mchlp1236/mac)），输入 `~/.config/clash/`，把里面的 YAML 文件复制备份。这是 ClashX README（现保留在 ClashX.Meta 仓库 master 分支）写明的默认目录。
3. 订阅链接到服务商后台重新复制，不要依赖旧客户端里缓存的文件。

## 两个去向

| 你想要的 | 去向 | 说明 |
|---|---|---|
| 继续在菜单栏操作 | [ClashX Meta](ClashX-Meta) | 默认配置目录是 `~/.config/clash.meta`，与 ClashX 不同，旧配置要手动复制过去 |
| 完整设置窗口、覆写和日志 | [Clash Verge Rev](Clash-Verge-Rev) | Intel 与 Apple 芯片有各自的安装包 |

## 迁移后确认

- 节点和策略组是否正常显示。
- 配置报错时看错误信息中的字段名：新客户端用 Mihomo（Clash Meta）内核，个别旧写法可能需要调整。
- 删除 ClashX 之前，确认新客户端已经稳定使用一段时间。

## 界面截图

以下是旧版界面截图，仅供迁移时对照。截图对应的版本没有逐张核对，实际界面以你安装的版本为准。

![ClashX 界面截图 1](https://github.com/user-attachments/assets/a3ddcb7b-d65c-497f-9dfc-a5196d761850)

![ClashX 界面截图 2](https://github.com/user-attachments/assets/5692bf5d-c035-43ff-bcbe-baa6088688d5)

![ClashX 界面截图 3](https://github.com/user-attachments/assets/2a501a4c-ca57-4652-8a6a-a83b9fd8e221)

![ClashX 界面截图 4](https://github.com/user-attachments/assets/ca340b04-7ff4-44dc-8ffa-39f04f5b137c)

![ClashX 界面截图 5](https://github.com/user-attachments/assets/3bfaf404-1a86-4fcd-947f-79d559334aa8)

![ClashX 界面截图 6](https://github.com/user-attachments/assets/d20961af-ff85-4083-a3d3-b5757404df7e)

## 官方来源

- [ClashX 原 README（保留在 ClashX.Meta 仓库 master 分支，含默认配置目录 `~/.config/clash`）](https://github.com/MetaCubeX/ClashX.Meta/blob/master/README.md)

## 第三方介绍站（非官方）

下列都是第三方站点。原项目发布页目前无法打开，这些站点提供的文件无法与原始发布核对，是否使用请自行判断。另外，ClashX Meta 的 README（meta 分支）写明 ClashX / ClashX Pro / ClashX Meta 没有官方网站，任何自称官网的站点都是骗局。

- [clashx.org 上标为“GitHub 下载”的页面](https://clashx.org/clashx-github/)：第三方站点，不是 github.com，也不是原项目发布页。
- [clashx.org 的 ClashX 下载页](https://clashx.org/clashx-download/)：第三方站点，非项目官方。
- [clashx.org 首页](https://clashx.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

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
