# 直播与通话

[使用指南](https://github.com/Shizoukia/Zankyo/wiki/ZH-Home) · [English](https://github.com/Shizoukia/Zankyo/wiki/Streaming)

## OBS

1. 在合成器打开 **Stream**。Windows 先[分配 Stream 线路](https://github.com/Shizoukia/Zankyo/wiki/ZH-Routing#windows)。
2. 在 OBS 添加「音频输入采集」，选择 `Zankyo - Stream`。Windows 选择对应线路的录音端。
3. 点亮要直播的通道右侧纸飞机，用右侧推子调音量。麦克风默认不送直播，需要人声时单独点亮它。
4. 录一小段回放。如果有重音，检查 OBS 的「桌面音频」或其他麦克风来源是否重复采集。

想听到自己，点亮麦克风卡片左侧的**耳机**。这个操作不会改变直播发送状态。

## TeamSpeak 等通话软件

通话输入选 `Zankyo - Microphone` 或虚拟麦克风线路的录音端。物理麦克风在 Zankyo 里选，这样对方才能听到处理后的人声。

分享音乐时，把播放器拖到「媒体」，在「输出与混音 → 混入虚拟麦克风」中取消媒体静音，从低音量开始调。把通话软件的播放声音分到「聊天」，避免把对方的声音送回去。

麦克风静音只会停止人声。要一起停止音乐发送，关闭「虚拟麦克风」。
