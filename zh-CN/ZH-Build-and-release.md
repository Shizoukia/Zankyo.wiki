# 构建与发布

[使用指南](https://github.com/Shizoukia/Zankyo/wiki/ZH-Home) · [English](https://github.com/Shizoukia/Zankyo/wiki/Build-and-release)

安装稳定版 Rust、rustfmt 和 Clippy，在仓库根目录执行以下检查。

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

macOS 和 Linux 还可以执行 `sh tests/native/run.sh` 检查原生音频模块。

| 系统 | 依赖 | 构建命令 |
| --- | --- | --- |
| macOS | Apple Silicon、Xcode 26+ | `sh packaging/build-macos.sh` |
| Windows | MSVC、Windows SDK、NSIS | 先运行 `cargo build --locked --release`，再运行 `makensis /INPUTCHARSET UTF8 packaging\zankyo.nsi` |
| Debian | build-essential、pkg-config、libpulse-dev、libxcb1-dev | `sh packaging/linux/build.sh deb` |
| Arch | base-devel、libpulse、libxcb | 以普通用户执行 `sh packaging/linux/build.sh arch` |

macOS 和 Windows 安装包在 `target/release`，Linux 安装包在 `target/linux`。

## GitHub Actions

提交 PR 或推送到 `main` 会触发[三端构建](https://github.com/Shizoukia/Zankyo/actions/workflows/build.yml)。推送与 Cargo 版本一致的标签（如 `v0.1.0-pre.1`），所有平台构建通过后会发布四个安装包和 `SHA256SUMS`。预览版标签会生成 GitHub 预发布版本。
