# Installation

[Wiki](https://github.com/Shizoukia/Zankyo/wiki/Home) · [简体中文](https://github.com/Shizoukia/Zankyo/wiki/ZH-Installation)

Get a package from [Releases](https://github.com/Shizoukia/Zankyo/releases). For a development build, open a successful [Actions run](https://github.com/Shizoukia/Zankyo/actions/workflows/build.yml) and extract the artifact for your platform.

| Platform | Install |
| --- | --- |
| macOS 14.2+ on Apple Silicon | Open `Zankyo.pkg`. The installer restarts Core Audio, briefly interrupting playback. Preview builds are not notarized. |
| Windows 11 x64 | Run `Zankyo-Setup.exe`. App routing works without an additional driver. See [VB-CABLE](https://github.com/Shizoukia/Zankyo/wiki/Routing#windows) for virtual devices. |
| Debian / Ubuntu amd64 | Run `sudo apt install ./zankyo_*.deb` in the download folder. |
| Arch Linux x86_64 | Run `sudo pacman -U ./zankyo-*.pkg.tar.zst` in the download folder. |

On Linux, use PipeWire with `pipewire-pulse` or PulseAudio. Launch Zankyo as your desktop user.

On macOS, allow microphone access for voice capture and system audio recording for app capture when prompted. Reopen the setup guide under **Settings → Startup and devices**.

## Updates

Use **Settings → About → Check for updates**. For private releases, sign in with `gh auth login` using an account with access. Preview builds can see newer previews. Download and install the selected package manually.

## Uninstall

- **macOS** — Stop the engine. Under **Settings → Startup and devices**, turn off **Start at login** and select **Remove driver** before deleting the app. Quit and remove Zankyo from Applications. To reinstall the driver, run the package again.
- **Windows** — Choose **Stop and quit** in the tray, confirm, then uninstall Zankyo from Installed apps. The uninstaller asks separately before deleting settings. Third-party cables remain installed.
- **Linux** — Quit, run `zankyo --cleanup` as your desktop user, then run `sudo apt remove zankyo` or `sudo pacman -R zankyo`.
