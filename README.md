# PGST Link · 酒鬼女神设备联动

让单轴设备跟着《PUKEY GODDESS SHOT TRICK》（酒鬼女神）的酒局一起动：举杯提前出动、小口大口节奏分明、出牌快速折返、大额结算与终局加强、待机跟随女神动作，另附一个对白彩蛋。

> **下载**：[Releases · v1.0.1](https://github.com/Oblivious0214/PGST-Link/releases/latest)（`PGST-Release-1.0.1-27263398.zip`，含 UE4SS 加载器，解压即装）
>
> Steam 库列表里有已拔出的硬盘或失效盘符时，安装器会跳过该库，继续查找游戏。遇到过「找不到驱动器」的用户请完整解压新版，从新目录运行接收端。
>
> Windows 64 位 · Steam 版 **仅支持 Build 27263398** · 单轴线性外设（LinearCmd）

## 推荐：抚物联动杯

<table>
<tr>
<td>
<p>PGST Link 由<strong>抚物工作室</strong>开发，推荐搭配我们自己的<strong>抚物联动杯（ServeU）</strong>。</p>
<p>联动级高速电机，响应快、行程足，跟得上酒鬼女神的高速出牌与结算；支持 200+ 款游戏、视频、VR 及 <a href="https://github.com/Oblivious0214/dsh-qqbot">AI 对话联动</a>，电脑手机都能用。</p>
<p><strong><a href="https://c.tb.cn/h.jU11PcxxOvQ1F3G?tk=IoorTANS3Nc">前往淘宝购买</a></strong>，或在淘宝搜索 <strong>「抚物工作室」</strong>。</p>
</td>
<td width="160"><img src="docs/images/device-cutout.jpg" alt="抚物联动杯" width="150"></td>
</tr>
</table>

## 有什么

| 场景 | 联动效果 |
| --- | --- |
| 举杯饮用 | 双方举杯提前出动，小口缓动、大口更快更长，持续到结算 |
| 出牌与大额结算 | 出牌快速往返；单杯增量 >10 与终局触发高速加强 |
| 对局待机 | 选牌、选酒时跟随女神动画节拍 |
| 对白彩蛋 | 对白新增「酒足饭饱思______了」，触发原版台词与原声 |

## 快速开始

1. **安装**：从 [Releases](https://github.com/Oblivious0214/PGST-Link/releases/latest) 下载并**完整解压**压缩包。退出游戏，打开 `output\pgst-receiver.exe → 安装 → 安装／修复`（已内置 UE4SS v4.0.0，不用另下）。
2. **连接**：打开 **ServeU Central**（集成模式）或 [Intiface Central](https://intiface.com/)，开启 Buttplug 服务（默认 `ws://127.0.0.1:12345`）并连上设备。
3. **开玩**：从 Steam 进入对局，在接收端点 **启用联动**。首次使用建议先点 **动作测试** 确认行程与方向，右侧可调行程（默认 5–95）与限速（默认 **350 unit/s**，范围 20–500，调完点「应用」）。

<p align="center"><img src="docs/images/receiver-ui.png" alt="PGST Link 联动接收端界面" width="680"></p>

## 注意安全

**无论使用什么设备，都请注意安全。首次使用先在默认或更低限速下小幅测试，不适立即急停，必要时直接关闭电源。**

- 接收端窗口在前台按 **空格** 或点 **急停**（急停后需手动重新点「启用联动」）；`Ctrl+Shift+F9` 为全局启用／暂停，**不是急停**。
- 游戏通过 Steam 更新后联动会自动停用，退出游戏后仍可卸载；建议在 Steam 将本作设为「仅在启动时更新」。

<details>
<summary>命令行安装、卸载与日志路径（点击展开）</summary>

在解压根目录运行 PowerShell：

```powershell
# 检测 / 安装（多份游戏时追加 -GameDir "<游戏根目录>"，非 Binaries\Win64）
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action detect
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action install

# 卸载（先退出游戏，使用安装时同一 Windows 用户，保留存档与其他 Mod）
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Uninstall.ps1"
```

卸载依赖 `%LOCALAPPDATA%\PGST-Setup\`，请勿提前删除。反馈问题常用日志（均仅存本机，发送前注意检查路径）：
- 加载器：`游戏根目录\PUKEY_GODDESS_SHOT_TRICK\Binaries\Win64\ue4ss\UE4SS.log`
- 联动与动作：`%LOCALAPPDATA%\PGSTLink-<会话标识>.log`、`%LOCALAPPDATA%\PGSTReceiver-drink.ndjson`
- 游戏端参数：`%LOCALAPPDATA%\PGSTLink-settings.ini`

</details>

## 许可证与声明

[MIT](LICENSE)。内置第三方加载器 UE4SS v4.0.0 同为 MIT 许可，版权全文见压缩包内 `THIRD-PARTY-NOTICES.txt`；设备协议基于 [Buttplug](https://buttplug.io/)。

非官方粉丝 Mod，与游戏开发商、发行方无关，包内不含任何游戏资源；使用风险自负，如发行方提出要求会下架。
