# 应用分流

[使用指南](https://github.com/Shizoukia/Zankyo/wiki/ZH-Home) · [English](https://github.com/Shizoukia/Zankyo/wiki/Routing)

引擎接管默认输出后，使用系统默认设备的应用会进入 `Zankyo - Global`。混音器处理后，再送到「输出与混音」里指定的耳机或音箱。直接指定物理设备的应用可能绕过 Global。

## 管理通道

- 点「输出」旁的 **＋** 新建软件通道，把正在播放的应用拖到卡片上。多个应用可以共用一个通道。
- macOS 和 Linux 可在通道详情选择「系统设备」。让播放器输出到这个设备，再让另一个软件选择同名输入，就能把声音传过去。
- 拖动通道调整顺序，右键删除自定义通道。一次删除多个通道时，在合成器里使用多选删除。
- 点「输入」旁的 **＋** 新建麦克风，每路独立选择输入、效果和发送目标。主麦克风始终保留。

## Windows

需要系统设备时，安装 [VB-CABLE](https://vb-audio.com/Cable/)，在「输出与混音 → VB-CABLE」分配用途。每条线路只能承担一个角色，按需分配即可。

| 示例线路 | 用途 | 外部应用选择 |
| --- | --- | --- |
| CABLE | 虚拟麦克风 | TeamSpeak 输入选 `CABLE Output` |
| CABLE-A | Stream | OBS 音频输入选 `CABLE-A Output` |
| CABLE-B | Global | 系统播放设备为 `CABLE-B Input` |

线路两端都设为 48 kHz。「重命名」可以修改显示名称。新增通道使用软件分流。未分配 Global 线路时，未分流应用仍会直接播放。

## 桌面与托盘

系统托盘可用时，可在「设置 → 启动与设备」隐藏 Dock 或任务栏图标。Linux 仅在 X11 下支持此选项。托盘可重新打开窗口、调音量或选择「停止并退出」。
