# Build and release

[Wiki](https://github.com/Shizoukia/Zankyo/wiki/Home) · [简体中文](https://github.com/Shizoukia/Zankyo/wiki/ZH-Build-and-release)

Install stable Rust with rustfmt and Clippy. Run these commands from the repository root.

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

On macOS and Linux, run `sh tests/native/run.sh` for the native audio tests.

| Platform | Requirements | Build |
| --- | --- | --- |
| macOS | Apple Silicon, Xcode 26+ | `sh packaging/build-macos.sh` |
| Windows | MSVC, Windows SDK, NSIS | `cargo build --locked --release` then `makensis /INPUTCHARSET UTF8 packaging\zankyo.nsi` |
| Debian | build-essential, pkg-config, libpulse-dev, libxcb1-dev | `sh packaging/linux/build.sh deb` |
| Arch | base-devel, libpulse, libxcb | `sh packaging/linux/build.sh arch` as a regular user |

The macOS and Windows installers appear in `target/release`. Linux packages appear in `target/linux`.

## GitHub Actions

[Build and release](https://github.com/Shizoukia/Zankyo/actions/workflows/build.yml) builds all three platforms on pull requests and pushes to `main`. Pushing a tag matching the Cargo version, such as `v0.1.0-pre.1`, publishes four packages and `SHA256SUMS` after all builds pass. Preview tags produce a GitHub pre-release.
