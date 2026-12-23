# 安装与卸载

[使用指南](https://github.com/Shizoukia/Zankyo/wiki/ZH-Home) · [English](https://github.com/Shizoukia/Zankyo/wiki/Installation)

在 [Releases](https://github.com/Shizoukia/Zankyo/releases) 下载安装包。试用开发版时，打开成功的 [Actions 构建](https://github.com/Shizoukia/Zankyo/actions/workflows/build.yml)，下载并解压对应平台的产物。

| 平台 | 安装方式 |
| --- | --- |
| macOS 14.2+，Apple Silicon | 打开 `Zankyo.pkg`。安装时会重启 Core Audio，音频会短暂中断。预览版未经公证。 |
| Windows 11 x64 | 运行 `Zankyo-Setup.exe`。应用分流无需额外驱动，虚拟设备见 [VB-CABLE](https://github.com/Shizoukia/Zankyo/wiki/ZH-Routing#windows)。 |
| Debian / Ubuntu amd64 | 在下载目录运行 `sudo apt install ./zankyo_*.deb`。 |
| Arch Linux x86_64 | 在下载目录运行 `sudo pacman -U ./zankyo-*.pkg.tar.zst`。 |

Linux 需要 PipeWire 搭配 `pipewire-pulse`，或使用 PulseAudio。以桌面用户身份启动应用。

macOS 采集人声需要麦克风权限，采集应用声音可能需要系统音频录制权限。可在「设置 → 启动与设备」重新打开设置向导。

## 更新

点「设置 → 关于 → 检查更新」。私有仓库需先通过 `gh auth login` 登录有访问权限的账号。预览版可以检查更新的预览版本，下载和安装由你确认。

## 卸载

- **macOS**　停止引擎，进入「设置 → 启动与设备」，关闭登录启动并点击「清理驱动」。完成后退出并从「应用程序」移除 Zankyo。重装驱动时重新运行安装包。
- **Windows**　在托盘选择「停止并退出」并确认，从「已安装的应用」卸载。删除个人设置需要单独确认。第三方虚拟线路会保留。
- **Linux**　退出后以桌面用户身份运行 `zankyo --cleanup`，再运行 `sudo apt remove zankyo` 或 `sudo pacman -R zankyo`。
