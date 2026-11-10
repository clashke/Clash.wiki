# ClashX Meta macOS 安装与菜单栏设置

ClashX Meta 是 MetaCubeX 组织下的 macOS 菜单栏客户端。它当前的 README（仓库 meta 分支）写明基于 Mihomo 内核，支持 TUN 模式。日常操作都在菜单栏图标里完成：切换配置、选择节点、开关系统代理。需要可视化编辑覆写、查看详细日志时，完整设置窗口的客户端更方便。

<img alt="ClashX Meta" src="https://github.com/user-attachments/assets/55e762bc-6adf-4daf-a40e-ceb1b7332b7b" />

## 安装

1. 从 [ClashX Meta GitHub Releases](https://github.com/MetaCubeX/ClashX.Meta/releases) 下载 `ClashX.Meta.zip`。meta 分支 README 的安装链接指向的是 `MetaCubeX/Clash.Meta`（内核项目）的 Releases，不是本客户端，不要从那里下载。
2. 解压后把应用拖进“应用程序”文件夹。
3. 发布页只有这一个文件，没有分 Intel / Apple 芯片，也没有写最低 macOS 版本。本 Wiki 没有核实它在两种芯片上的运行情况。

首次打开时如果 macOS 拦截，先确认安装包来自项目的官方发布页，再按 [Apple 支持《在 Mac 上安全地打开 App》](https://support.apple.com/zh-cn/102445)操作：打开“系统设置”，点按“隐私与安全性”，向下滚动，点按“仍要打开”，在再次出现的提示中点按“打开”。Apple 同时说明：如果提示 App“已损坏”，可能是软件被修改或损坏，应重新从官方发布页下载，而不是设法绕过。不要为此更改整机的安全性设置。

## 在菜单栏里完成的事

- **选择配置**：README 写明默认配置目录是 `$HOME/.config/clash.meta`，默认文件名 `config.yaml`；可以用自定义文件名，在菜单栏的 Config 中切换。
- **导入远程配置**：README 给出 `clash://install-config?url=...` 形式的 URL Scheme，但这一节标注了“May not work”（可能无效）。服务商面板的一键导入不起作用时，手动添加配置。
- **端口**：README 说明要修改 ClashX Meta 自动生成的那份 `config.yaml`，再重新启动应用；自定义配置里的 `General` 部分会被忽略。
- **绕过代理的列表**：README 说明在菜单栏的 Config → Setting 中设置。

## 什么时候换成完整窗口

想在界面里管理多份订阅、写覆写、看连接和日志，可以用 [Clash Verge Rev](Clash-Verge-Rev) 或 [Sparkle](Sparkle)。两个客户端可以都装，但同一时间只让一个设置系统代理。

README 还写明：ClashX / ClashX Pro / ClashX Meta 没有官方网站，自称官网的站点都是骗局。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![ClashX Meta 界面截图 1](https://github.com/user-attachments/assets/e1ed5740-17a1-4295-9a51-bf248701f196)

![ClashX Meta 界面截图 2](https://github.com/user-attachments/assets/b5d3b102-d4de-41c3-98aa-6f746f56cafc)

![ClashX Meta 界面截图 3](https://github.com/user-attachments/assets/7e45636d-051d-4433-bf3a-5c861af567d6)

![ClashX Meta 界面截图 4](https://github.com/user-attachments/assets/7dc76448-c337-41b1-9ed5-5605f1b31dd3)

![ClashX Meta 界面截图 5](https://github.com/user-attachments/assets/063d6741-4a56-4610-974c-bfcf7aac4e27)

![ClashX Meta 界面截图 6](https://github.com/user-attachments/assets/261ed229-0da9-491b-be54-a33a21becdd3)

![ClashX Meta 界面截图 7](https://github.com/user-attachments/assets/e7698c59-5a36-4371-b1ba-e8c538c179c3)

![ClashX Meta 界面截图 8](https://github.com/user-attachments/assets/09692ecd-1b64-458c-bf0a-515589864198)

## 官方来源

- [ClashX Meta GitHub 项目](https://github.com/MetaCubeX/ClashX.Meta)
- [ClashX Meta GitHub Releases](https://github.com/MetaCubeX/ClashX.Meta/releases)
- [ClashX Meta README（meta 分支，当前 ClashX Meta 说明）](https://github.com/MetaCubeX/ClashX.Meta/blob/meta/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。另外，ClashX Meta 的 README（meta 分支）写明 ClashX / ClashX Pro / ClashX Meta 没有官方网站，任何自称官网的站点都是骗局。

- [clashxmeta.org 的 ClashX Meta 下载页](https://clashxmeta.org/clashx-meta-download/)：第三方站点，非项目官方。
- [clashxmeta.org 首页](https://clashxmeta.org/?utm_source=github&utm_medium=clashke)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [ClashX 迁移说明](ClashX)
- [Clash Verge Rev macOS 安装](Clash-Verge-Rev)
- [Sparkle macOS 安装](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashke-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashke-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashke-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashke-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashke-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
