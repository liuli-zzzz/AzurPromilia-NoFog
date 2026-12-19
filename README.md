<!-- AP_ANTI_CENSOR_LATEST:1.2.3 -->

<p align="center">
  <img src="assets/app_icon.png" width="76" alt="蓝色星原全区服反和谐助手图标">
</p>

<h1 align="center">蓝色星原全区服反和谐助手</h1>

<p align="center">
  <strong>游戏外修改 · 无需注入 · 三项功能独立还原</strong><br>
  《蓝色星原：旅谣》日服 · 国服 · 台服　｜　Windows 10 / 11 64 位　｜　免费 · 免安装
</p>

<p align="center">
  <a href="https://dl.taisi.gripe/gui-v1.2.3/AzurPromilia-AntiCensor-GUI-1.2.3.zip"><strong>下载 v1.2.3（27.94 MiB）</strong></a>
 　·　<a href="https://github.com/taisiringo/AzurPromilia-NoFog/releases/tag/gui-v1.2.3">GitHub 备用下载</a>
 　·　<a href="https://www.bilibili.com/video/BV1rJkQzzEbx/">B 站实机演示</a>
</p>

> [!IMPORTANT]
> **日服汉化更新预告 · 2026 年 12 月 19 日**
>
> 日服 PC 汉化工具将在几日后单独更新。上方下载的是反和谐助手，**不含汉化包**。已经装过汉化的玩家请保留原有安装记录和备份，新版发布后再按说明更新。

## 简介

### 安全声明

**先退出游戏，改好就能关掉助手。** 助手只在游戏关闭后修改本地资源，不向游戏进程注入 DLL，不读写游戏运行内存，也不接管显卡渲染。下次玩游戏时，无需让助手在后台运行。

| 工具类型 | 怎样生效 | 需要注意的风险 |
| --- | --- | --- |
| **本助手** | 在游戏启动前修改镜头、过场图或 UID 显示相关的资源，写入前先核对文件并备份 | 避免了向游戏进程加载第三方代码带来的冲突。游戏更新仍可能覆盖改动，文件校验也可能发现差异。 |
| 注入式画面 Mod | 游戏运行时加载额外代码，改变渲染或后处理效果 | 游戏或驱动更新后可能出现画面异常、崩溃，也可能与反作弊机制冲突。 |
| 读写内存型外挂 | 游戏运行时读取内部数据或改写游戏状态以获取优势 | 可能破坏公平性、触发反作弊处置，导致账号受限。 |

> [!WARNING]
> **修改客户端文件仍有账号风险。** 以上对比只说明技术差异，无法保证免受处罚。请先核对所在区服的规则。以日服为例，[使用条款第 11 条第 17 项](https://home.azurpromilia.jp/terms/user)禁止擅自改动服务。

### 功能预览

拉近镜头时想让角色保持可见，打开**反虚化**就够了。拍照前可以单独隐藏左下角 UID，拍完再恢复显示，镜头设置不变。想看隐藏插画，也能先预览再决定是否开启。

| 01　选择区服 | 02　角色反虚化 |
| :---: | :---: |
| [![选服页显示日服、国服和台服三个独立入口](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/servers.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/servers.png) | [![反虚化已开启，右侧可恢复原版效果](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/camera.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/camera.png) |
| 一套助手切换三服，分别记住游戏目录 | 查看当前状态，随时恢复原版效果 |
| **03　恢复过场图** | **04　隐藏 UID** |
| [![过场图页面显示大图预览、随机出现条件与隐藏过场图按钮](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/gallery.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/gallery.png) | [![隐藏左下角 UID 的独立开关处于已隐藏状态](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/uid.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/595cd4cb20ef01117b103087095f95b7c0573377/v1.2.3/uid.png) |
| 预览插画，查看哪些加载场景会出现 | 只切换左下角 UID，不影响反虚化 |

*点击图片查看原图。截图来自 v1.2.3 实际界面，目录与开关状态使用演示数据。*

[首次使用](#下载与使用) · [功能与还原](#核心功能) · [备份与校验](#备份与校验) · [热更后怎么办](#常见问题) · [反馈问题](#交流与反馈)

## 下载与使用

1. **退出游戏和启动器。** 检查任务栏右下角的托盘，确认启动器也已退出。升级前请关闭旧助手。
2. **完整解压到新空文件夹。** 双击 `蓝色星原全区服反和谐助手-1.2.3.exe`，让它和 `_internal` 文件夹保持在一起。不要在压缩包里直接运行。
3. **选区服，核对目录，再点需要的功能。** 支持带中文和空格的路径。找不到游戏时点「选择目录」。等底部提示操作完成后，再启动游戏。

<details>
<summary><strong>核对下载文件是否完整</strong></summary>

[GitHub 正式发布页](https://github.com/taisiringo/AzurPromilia-NoFog/releases/tag/gui-v1.2.3) 和 [Cloudflare R2 高速下载](https://dl.taisi.gripe/gui-v1.2.3/AzurPromilia-AntiCensor-GUI-1.2.3.zip) 提供同一份压缩包。中文、英文文件名均可用，校验时请选择下载的 ZIP 原文件。

- 中文名　`蓝色星原全区服反和谐助手-1.2.3.zip`
- 英文名　`AzurPromilia-AntiCensor-GUI-1.2.3.zip`
- 文件大小　29,299,576 字节（27.94 MiB）

在下载目录打开 PowerShell，运行下面的命令。若文件名不同，请把引号里的内容换成实际文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AzurPromilia-AntiCensor-GUI-1.2.3.zip"
```

将结果中的 Hash 与下方 SHA-256 逐位对照，字母大小写不影响结果。如果不一致，请勿运行，重新从发布页下载。

```text
3463bd9536cc126ed1ddb3fc85671528d0e63ea2a57b051cf621138f5fac6fdb
```

</details>

## 核心功能

| 想做什么 | 在助手里怎么做 | 如何恢复 |
| --- | --- | --- |
| 拉近镜头时保持角色可见 | 点「开启反虚化」，覆盖探索、战斗、主界面、对话和技能演出等镜头 | 点「恢复原版效果」 |
| 拍照或录屏时隐藏左下角 UID | 在「隐藏 UID」页打开开关，个人名片等其他位置仍可能显示 UID | 关闭同一个开关 |
| 看原本隐藏的加载插画 | 先点「大图预览」查看插画和出现条件，再点「恢复过场图」。符合条件时随机出现 | 点「隐藏过场图」 |
| 日常直接启动游戏 | 点「桌面快捷方式」，新建游戏直启入口 | 原启动器会保留，大版本更新时照常使用 |

**v1.2.3 改进了过场图异常时的处理。** 如果只有过场图配置与热更清单不一致，且其他检查通过，助手只暂停过场图操作。你仍可使用反虚化和 UID 开关，点「查看诊断」就能看到处理步骤。

## 备份与校验

| 操作阶段 | 助手会检查什么 |
| --- | --- |
| 选择游戏 | 分开保存日服、国服、台服的目录与备份。所选区服与客户端不匹配时，阻止写入。 |
| 写入前 | 检查进程占用、目录权限和可用空间，核对目标资源并保留原版备份。 |
| 写入后 | 复查修改结果。写入过程中发生异常时，尝试回滚到操作前的状态。 |
| 还原时 | 优先核对本地备份。日服缺少匹配的镜头原件时，可从游戏官方服务器下载并校验对应热更文件。国服、台服使用本地恢复。 |
| 助手自身更新 | 先验证更新清单的数字签名，再核对下载包的大小和 SHA-256。校验不通过就停止自动替换。 |

**请保留游戏目录里的备份。** 离线恢复可以还原默认虚化效果，文件内容可能与官方原件不同。

## 常见问题

<details>
<summary><strong>游戏更新或启动器修复后，反虚化只剩 1/5，怎么办？</strong></summary>

启动器修复后，部分热更镜头可能仍在生效。退出游戏和启动器，回到助手点「检查」。

- **想继续使用**，点「补齐反虚化」。
- **想恢复默认虚化**，点「恢复原版效果」。完成后可以查看哪些文件来自本地备份、日服官方原件或离线恢复。

</details>

<details>
<summary><strong>日服提示 AP-VER-05，想保留中文，该怎么处理？</strong></summary>

**装过日服汉化**的玩家，先退出游戏和启动器，在汉化工具里点「只读检查」。根据结果选择「重新应用汉化」，或核对「智能修复」方案后再确认。**想恢复日文时才选「还原」。** 遇到记录或备份异常，请保留现场，按提示处理。

**未装汉化，或工具明确提示检查热更**的玩家，请使用游戏内的「资源检查」。

1. 启动日服游戏，等更新完成。看到中央的蓝色水晶和底部的「开始旅程」后，先别进入游戏世界。
2. 点右侧竖排从上往下第 2 个图标，认准铃铛上方交叉的扳手和锤子。按提示检查并修复资源。启动器里的「修复游戏」无法处理这类热更资源。

完成对应操作后，退出游戏和启动器，回助手点「检查」。不要手动删除游戏文件、安装记录或备份。

</details>

<details>
<summary><strong>从旧版升级，原来的设置和备份怎么办？</strong></summary>

助手提示更新时，点「立即更新」。下载中断可以在原目录重试。如果提示更新恢复未完成，请保留原目录，先按提示恢复。

手动升级时，把新版完整解压到新空文件夹。使用 1.1、1.2、1.2.1 或 1.2.2 的玩家可按提示继承设置。找不到旧版时，关闭助手后可将旧目录的 `安装路径.json` 复制到新版目录。

请保留游戏目录里的原版备份。日服为 `.nofog-auto-jp-backup`，国服为 `.nofog-auto-cn-backup`，台服为 `.nofog-auto-tw-backup`。

</details>

<details>
<summary><strong>提示拒绝访问、WinError 5，或安全软件拦截怎么办？</strong></summary>

先确认游戏、启动器和其他助手窗口已经退出，解压目录可写，主程序旁的 `_internal` 文件夹完整。如果 Windows 安全中心有拦截记录，请先核对下载来源和压缩包校验值，记下错误编号。请勿关闭系统防护或把整个目录加入排除项。

</details>

## 交流与反馈

**完全免费，严禁倒卖。** 作者 `taisiringo` 未授权任何个人或机构收费出售。请从[本仓库发布页](https://github.com/taisiringo/AzurPromilia-NoFog/releases)、本页列出的高速下载链接或免费交流 QQ 群 **1135477163** 获取。

遇到问题时，点「查看诊断」，复制报错信息，附上区服、助手版本和出错前的操作，发到交流群或[提交 Issue](https://github.com/taisiringo/AzurPromilia-NoFog/issues)。发送前请检查是否包含个人信息，不要公开上传完整日志、路径配置或备份。

本仓库仅发布助手成品和使用说明，不公开源代码。
