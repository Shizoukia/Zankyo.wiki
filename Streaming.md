# OBS and voice chat

[Wiki](https://github.com/Shizoukia/Zankyo/wiki/Home) · [简体中文](https://github.com/Shizoukia/Zankyo/wiki/ZH-Streaming)

## OBS

1. Turn on **Stream** in the mixer. On Windows, [assign a Stream cable](https://github.com/Shizoukia/Zankyo/wiki/Routing#windows) first.
2. In OBS, add **Audio Input Capture**. Select `Zankyo - Stream` or the cable’s recording endpoint on Windows.
3. Enable the paper plane on each channel you want to broadcast. Set levels with the right faders. The microphone starts muted on this bus.
4. Record a short test. If you hear an echo, check whether OBS also captures the same audio through Desktop Audio or an extra mic source.

To monitor your own voice, enable the **headphones** on the mic card. This leaves the Stream send unchanged.

## TeamSpeak and other calls

Select `Zankyo - Microphone` or your virtual mic cable’s recording endpoint as the call input. Choose the physical mic inside Zankyo so calls receive the processed signal.

To share music, route the player to **Media** and unmute **Media** under **Outputs → Mix into virtual microphone**. Start with a low level. Keep incoming call audio on **Chat** to avoid sending other voices back.

Muting the mic stops your voice. Turn off **Virtual mic** to stop everything sent to that device.
