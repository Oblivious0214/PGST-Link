# PGST Link · 酒鬼女神设备联动

让单轴设备跟着《PUKEY GODDESS SHOT TRICK》（酒鬼女神）的酒局动起来：双方举杯提前出动、小口大口节奏分明、出牌快速折返、大额结算与终局加强、待机跟随女神动画，另附一个对白彩蛋。

> 下载最新版：[Releases · v1.0.0](https://github.com/Oblivious0214/PGST-Link/releases/latest)（`PGST-Release-1.0.0-27263398.zip`，校验码见同页 `.sha256`）
>
> Windows 64 位，Steam 版游戏，**仅支持 Build 27263398**。UE4SS v4.0.0 加载器已随包附带，解压即装，无需另外下载。

<p align="center"><img src="docs/images/receiver-ui.png" alt="PGST Link 联动接收端界面" width="760"></p>

## 有什么

| 功能 | 说明 |
| --- | --- |
| 举杯提前联动 | 女神与玩家举杯即提前出动，小口保留缓动、大口更快更长，持续往复直到结算 |
| 出牌与大额结算 | 出牌快速往返；单杯增量超过 10 及终局触发高速加强，把高潮拉满 |
| 待机跟随女神 | 选牌、选酒等对局待机画面直接跟随女神动作节拍，不再干等 |
| 对白彩蛋 | 部分女神对白新增「酒足饭饱思______了」选项，按当前游戏语言触发原版台词与原声（取不到原声时只显示字幕） |
| 一键安装与实时调参 | 接收端内置安装／修复，支持 6 项独立动作测试、空格急停、行程与 20–500 unit/s 限速调节 |

## 推荐：抚物联动杯

<table>
<tr>
<td>
<p>PGST Link 由<strong>抚物工作室</strong>开发，推荐搭配我们自己的<strong>抚物联动杯（ServeU）</strong>。</p>
<p>采用联动级高速电机，响应快、行程足，跟得上酒鬼女神的高速出牌与结算节奏；搭配 <strong>ServeU Central</strong> 或 <strong>Intiface Central</strong> 即可开玩。</p>
<p>除了本作，还支持 200+ 款游戏联动、视频脚本同步、VR 以及 <a href="https://github.com/Oblivious0214/dsh-qqbot">AI 对话联动</a>，电脑和手机都能用。</p>
<p><strong><a href="https://c.tb.cn/h.jU11PcxxOvQ1F3G?tk=IoorTANS3Nc">前往淘宝购买</a></strong>，或在淘宝搜索 <strong>「抚物工作室」</strong>。</p>
</td>
<td width="160"><img src="docs/images/device-cutout.jpg" alt="抚物联动杯" width="150"></td>
</tr>
</table>

## 快速开始

### 1. 准备环境与下载

- **系统与游戏**：Windows 64 位、Steam 版《PUKEY GODDESS SHOT TRICK》**Build 27263398**，以及 WebView2 运行库（Windows 10／11 一般已自带）。
- **设备服务**：**ServeU Central**（集成模式）或 [Intiface Central](https://intiface.com/)，开启 Buttplug v3 服务（默认 `ws://127.0.0.1:12345`），连接支持线性位移指令（LinearCmd）的单轴外设。
- **下载解压**：前往 [Releases](https://github.com/Oblivious0214/PGST-Link/releases/latest) 下载 `PGST-Release-1.0.0-27263398.zip`，**完整解压**到任意目录，不要在压缩包里直接运行。

### 2. 安装 Mod

1. 先退出游戏。
2. 打开解压目录中的 `output\pgst-receiver.exe`。
3. 切到 **安装** 页，点击 **安装／修复**。

UE4SS v4.0.0 官方原包已放在 `dependencies` 目录，安装时会自动校验并提取。文件缺失时再运行一次安装即可修复，每次都会另存本地备份；若游戏目录已有其他版本的加载器、同名文件，或本 Mod 文件被改动过，安装会停下并提示冲突，不会覆盖。

<details>
<summary>命令行安装或手动指定游戏目录（点击展开）</summary>

在解压后的根目录用 PowerShell 运行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action detect
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action install
```

安装器会自动遍历所有 Steam 库。找不到游戏，或电脑上有多份游戏时，用 `-GameDir` 指定游戏根目录（`steamapps\common` 下的本作文件夹，**不是** `Binaries\Win64`）：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action install -GameDir "<游戏根目录>"
```

</details>

### 3. 连接设备并启用联动

1. 打开 **ServeU Central**（集成模式）或 **Intiface Central**，启动服务并连上外设。
2. 打开接收端 `output\pgst-receiver.exe`。
3. 从 Steam 启动游戏，进入对局。
4. 点击 **启用联动**。接收端会自动连接设备服务，单台外设自动选中；多台时如能认出上次用的那台会自动选中，否则在右上角手动选择。如果还没进对局，会提示进局后再点一次。

### 4. 先试动作，再调行程与限速

第一次使用，建议先在运行页的 **动作测试** 里点几下，确认外设的行程与方向（动作测试不需要游戏数据，会直接驱动外设）。

运行页右侧可调行程上下限和限速：

- 默认行程 **5–95**，限速 **350 unit/s**（可调范围 20–500，每格 10）。
- 所有动作都按 500 设计。限速低于 500 时，超出部分会放慢；跟随画面的动作会缩短行程来保住节拍。
- 调完点击右下角 **应用** 才生效，**还原** 可撤销未应用的修改。

## 注意安全与急停

> **无论使用什么设备，都请注意安全。首次使用建议从默认限速（350 unit/s）或更低开始，先用「动作测试」小幅确认；使用中如有不适立即急停，必要时直接关闭设备电源。**

- **急停**：接收端窗口在前台时按 **空格**，或点击 **急停** 按钮。急停后需手动重新点击 **启用联动**。
- **全局暂停**：`Ctrl+Shift+F9` 是启用／暂停联动的全局快捷键，**不是急停**。
- **异常停止**：若接收端提示「停止未确认」，请直接检查外设。

## 对白彩蛋

部分女神对白的选项后面会多出「酒足饭饱思______了」。点击后，女神会用当前游戏语言说一句原版台词并播放原声，能认出原版开局选项时会接着开局；取不到原声时只显示字幕。

## 游戏更新以后

当 Steam 更新游戏、版本不再是 **Build 27263398** 时：

- 接收端停止联动，彩蛋不加载；
- 安装和修复会被拒绝；
- 退出游戏后仍然可以正常卸载。

后续如适配新版本，会另发新包。不想被自动更新打断的话，建议在 Steam 中将本作的更新方式改为 **「仅在启动时更新」**。

## 卸载

退出游戏，在解压后的根目录运行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Uninstall.ps1"
```

多份游戏时同样加 `-GameDir "<游戏根目录>"`。卸载只删除本 Mod 安装的文件，游戏存档、其他 Mod、接收端设置和日志都会保留。

请使用安装时的同一个 Windows 用户卸载，并且不要删除 `%LOCALAPPDATA%\PGST-Setup`，该目录记录了安装归属清单及安装前备份。

## 问题反馈与日志位置

<details>
<summary>查看本地日志与配置文件路径（点击展开）</summary>

| 内容 | 位置 |
| --- | --- |
| 加载器日志 | 游戏根目录下 `PUKEY_GODDESS_SHOT_TRICK\Binaries\Win64\ue4ss\UE4SS.log` |
| 联动日志 | `%LOCALAPPDATA%\PGSTLink-<会话标识>.log`，默认保留 12 份 |
| 喝酒动作记录 | `%LOCALAPPDATA%\PGSTReceiver-drink.ndjson` |
| 游戏端参数 | `%LOCALAPPDATA%\PGSTLink-settings.ini`，下次启动游戏时读取 |
| 安装记录与备份 | `%LOCALAPPDATA%\PGST-Setup\` |

日志只保存在本机，不会上传。日志里可能包含你电脑上的文件路径，发给别人之前请先检查。

</details>

## 声明与第三方组件

- **免责声明**：本 Mod 为非官方粉丝作品，与游戏开发商、发行方无关，包内不含任何游戏资源。修改游戏运行可能不符合发行方规定，使用风险自负；如发行方提出要求，本 Mod 会下架。
- **第三方组件**：UE4SS v4.0.0（MIT 许可，版权与许可全文见压缩包内 `THIRD-PARTY-NOTICES.txt`）；设备控制基于 [Buttplug](https://buttplug.io/) v3 协议。
