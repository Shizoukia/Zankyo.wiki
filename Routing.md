# Routing

[Wiki](https://github.com/Shizoukia/Zankyo/wiki/Home) · [简体中文](https://github.com/Shizoukia/Zankyo/wiki/ZH-Routing)

When the engine takes over the default output, apps using that output play through `Zankyo - Global`. Zankyo mixes them and sends the result to the physical device selected under **Outputs**. An app pinned to a physical device can bypass Global.

## Channels

- Click **+** next to **Output** to create a software channel. Drag a playing app onto its card. Apps can share a channel.
- On macOS and Linux, choose **System device** in the channel settings to expose a named device to other apps. Select it as the player’s output and as another app’s input to pass audio between them.
- Drag a channel to reorder it. Right-click a custom channel to delete it. Use multi-select in the mixer to remove several at once.
- Click **+** next to **Input** for another microphone. Each mic has its own input devices, effects and sends. The main microphone stays available.

## Channel colors and balance

Right-click a card title or a sidebar channel to pick a color. Open the channel to set a custom color. Master color is in **Outputs**. Select **Use theme color** to reset it.

Connect the dots below two cards to add a balance bar. Each color shows that channel’s share of the headphone mix setting. At 46% / 54%, the left color fills 46% of the bar. Drag the divider to change the split. The Stream mix stays independent. Reordering cards keeps the colors and levels with their channels.

## Windows

Use [VB-CABLE](https://vb-audio.com/Cable/) when an app needs a system device. In **Outputs → VB-CABLE**, assign one role per cable. Only allocate the roles you use.

| Example cable | Role | Device selected outside Zankyo |
| --- | --- | --- |
| CABLE | Virtual microphone | TeamSpeak input → `CABLE Output` |
| CABLE-A | Stream | OBS audio input → `CABLE-A Output` |
| CABLE-B | Global | System playback → `CABLE-B Input` |

Set both ends to 48 kHz. The **Rename** action changes display names. Adding a channel creates a software route. Without a Global cable, unassigned apps keep playing directly.

## Desktop controls

Use **Settings → Startup and devices** to hide the Dock or taskbar icon when the tray is available. Linux supports this on X11. The tray lets you reopen the mixer, change levels or choose **Stop and quit**.
