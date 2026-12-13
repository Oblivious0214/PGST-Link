# PGST 联动 1.0.0（PUKEY GODDESS SHOT TRICK）

下载：[Releases](https://github.com/Oblivious0214/PGST-Link/releases/latest) 页面的 PGST-Release-1.0.0-27263398.zip，校验码见同页 .sha256 文件。

非官方粉丝 Mod。读取对局里双方喝酒、出牌、胜负和女神待机动画，通过本机 Buttplug v3 服务驱动单轴线性运动外设。另附一个对白彩蛋。

本 Mod 与游戏开发商、发行方无关。包内不含任何游戏资源。修改游戏运行可能不符合发行方的规定，使用风险自负。如发行方提出要求，本 Mod 会下架。

## 需要准备

- Windows 64 位，Steam 版游戏，**仅支持 Build 27263398**。
- WebView2 运行库。Windows 10／11 一般已自带。
- Intiface Central，或 ServeU Central 的集成模式。开启 Buttplug 服务，地址默认 `ws://127.0.0.1:12345`。
- 支持线性运动指令（LinearCmd）的单轴外设。

UE4SS v4.0.0 官方原包已放在 `dependencies` 目录，安装时自动校验并解压，不用另外下载。

## 安装

1. 退出游戏。
2. 把压缩包**完整解压**到任意目录，不要在压缩包里直接运行。
3. 打开 `output\pgst-receiver.exe`，在「安装」页点「安装／修复」。

也可以在解压后的根目录用 PowerShell 安装：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action detect
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action install
```

安装器会在所有 Steam 库里查找游戏。找不到，或者电脑上有多份游戏时，用 `-GameDir` 指定游戏根目录。根目录指 `steamapps\common` 下的本作文件夹，不是 `Binaries\Win64`：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Manage-PGST.ps1" -Action install -GameDir "<游戏根目录>"
```

文件缺失时再运行一次安装就能修复，每次都会另存一份本地备份。游戏目录里已有其他版本的加载器、同名文件，或本 Mod 的文件被改动过时，安装会停下并提示冲突，不会覆盖。

## 使用

1. 打开 Intiface Central（或 ServeU Central），连上外设。
2. 打开接收端 `output\pgst-receiver.exe`。
3. 从 Steam 启动游戏，进入对局。
4. 点「启用联动」。接收端会自动连接设备服务，只有一台外设时自动选中。有多台时，如果能认出上次用的那台就自动选中，否则在右上角手动选择。如果还没进对局，会提示进局后再点一次。

第一次使用，建议先在运行页的「动作测试」里点几下，确认外设的行程和方向。动作测试不需要游戏数据，会直接驱动外设。

### 急停

- 接收端窗口在前台时按**空格**，或点「急停」按钮。
- 急停后要手动重新点「启用联动」。
- `Ctrl+Shift+F9` 是启用／暂停联动的全局快捷键，**不是急停**。
- 接收端提示停止未确认时，请直接检查外设。

### 行程与限速

运行页右侧可以调行程上下限和限速。

- 默认行程 5–95，限速 **350 unit/s**。
- 限速可调 20–500，每格 10。
- 所有动作都按 500 设计。限速低于 500 时，超出的部分会放慢；跟随画面的动作会缩短行程来保住节拍。
- 调完点右下角「应用」才生效，「还原」可以撤销未应用的修改。

建议从默认值开始，熟悉后再慢慢往上调。

## 对白彩蛋

部分女神对白的选项后面会多出「酒足饭饱思______了」。点它，女神会用当前游戏语言说一句原版台词并播放原声，能认出原版开局选项时会接着开局。取不到原声时只显示字幕。

## 游戏更新以后

Steam 更新游戏、版本不再是 27263398 时：

- 接收端停止联动，彩蛋不加载；
- 安装和修复会被拒绝；
- 退出游戏后仍然可以卸载。

如果适配了新版本，会另发新包。不想被自动更新打断的话，可以在 Steam 里把本作的更新方式改成「仅在启动时更新」。

## 卸载

退出游戏，在解压后的根目录运行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Uninstall.ps1"
```

多份游戏时同样加 `-GameDir "<游戏根目录>"`。卸载只删除本 Mod 安装的文件，游戏存档、其他 Mod、接收端设置和日志都会保留。

请用安装时的同一个 Windows 用户卸载，并且不要删除 `%LOCALAPPDATA%\PGST-Setup`，那里记着安装了哪些文件以及安装前的备份。

## 文件位置（反馈问题时用）

| 内容 | 位置 |
|---|---|
| 加载器日志 | 游戏根目录下 `PUKEY_GODDESS_SHOT_TRICK\Binaries\Win64\ue4ss\UE4SS.log` |
| 联动日志 | `%LOCALAPPDATA%\PGSTLink-<会话标识>.log`，默认保留 12 份 |
| 喝酒动作记录 | `%LOCALAPPDATA%\PGSTReceiver-drink.ndjson` |
| 游戏端参数 | `%LOCALAPPDATA%\PGSTLink-settings.ini`，下次启动游戏时读取 |
| 安装记录与备份 | `%LOCALAPPDATA%\PGST-Setup\` |

日志只保存在本机，不会上传。日志里可能有你电脑上的文件路径，发给别人之前请先看一遍。

## 第三方组件

UE4SS v4.0.0，MIT 许可，版权与许可全文见 `THIRD-PARTY-NOTICES.txt`。
