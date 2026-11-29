# GooseMusic TinySkia

This is my TinySkia fork of GooseMusic. It is currently based on GooseMusic v1.7.0 and uses Iced's TinySkia renderer instead of WGPU.

The v1.7.0 code is on the [migration/upstream-v1.7.0-tiny-skia branch](https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr/tree/migration/upstream-v1.7.0-tiny-skia).

## Changes

- Based on GooseMusic `v1.7.0`.
- Uses Iced `0.14`.
- Uses `iced_tiny_skia 0.14.1` and `tiny-skia 0.11.4`.
- Enables Iced's `tiny-skia` feature and removes its explicit `wgpu` feature.
- Keeps the `image`, `svg`, `tokio`, `canvas`, `advanced`, `crisp`, `web-colors`, `x11`, and `wayland` features.
- Updates `Cargo.lock`.
- Includes the upstream v1.5.2–v1.7.0 changes, including the InnerTube migration (replacing the Python/`ytmusicapi` search path) and multi-author tracks.
- Keeps the fork's GitHub Releases updater, with release packaging for Linux and Windows.

The renderer change removes WGPU from the active dependency graph. The v1.7.0 lockfile diff has 13 insertions and 315 deletions.

The release workflow builds Linux and Windows assets with SHA-256 sidecars.

## Memory usage

In my comparison, the TinySkia build used about **54% less memory** than normal GooseMusic.

| Build | RSS | PSS |
|---|---:|---:|
| Normal GooseMusic | 156 MB | 144 MB |
| TinySkia fork | 72 MB | 66 MB |

These are approximate local figures, so results on other systems may differ.

## Build and testing

The v1.7.0 branch passes `cargo metadata --locked --no-deps`, `cargo check --locked`, and the fork updater tests. I also built the optimized release binary successfully on Linux x86_64 with LTO, one codegen unit, panic abort, and stripping enabled.

I tested audio playback, album artwork, mosaic rendering, and SVG rendering locally. The release binary has no WGPU components. I haven't run a macOS test yet, but I have ran a test on a Windows 11 VM and I faced no undocumented bugs, so compatibility on those platforms isn't confirmed. 

This build sustains a stable 60 FPS even when streaming music or using keyboard shortcuts.

## Cross-platform compatibility

The existing X11 and Wayland features are still enabled. Compared with upstream v1.7.0, this fork changes the renderer configuration and lockfile, the updater, the release workflows, the install script, and the README. The rest of the application source, including audio, providers, playback, media controls, and file handling, matches upstream.

In short, the interface is drawn with TinySkia, and updates come from this fork's releases. Builds and runtime checks have passed on Linux x86_64 and on a Win11 VM but other platforms still need real testing.

## Known issue

Very long track titles can overlap the next row in the upright track list. This is a tiny visual artifact that doesnt ruin the experience.

## Build

You need the Rust toolchain.

```bash
git clone --branch migration/upstream-v1.7.0-tiny-skia https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr.git
cd music_plr
cargo build --release --locked
```

The binary is in `target/release/`. At runtime, `yt-dlp` is needed for YouTube streaming and downloads (the app can download it for you), and Linux media controls need a D-Bus session bus.

Prebuilt Linux and Windows assets are available on the [v1.7.0-tiny-skia.2 release](https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr/releases/tag/v1.7.0-tiny-skia.2).

## Links

- [TinySkia v1.7.0 branch](https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr/tree/migration/upstream-v1.7.0-tiny-skia)
- [Release commit 3f351c5](https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr/commit/3f351c5487c1ce543aab3ea8cdeb00ce6f7867cc)
- [Release v1.7.0-tiny-skia.2](https://github.com/awfghHJVBKLDHIOWAEFGUH/music_plr/releases/tag/v1.7.0-tiny-skia.2)
- [Original GooseMusic project](https://github.com/GooseOb/music_plr)

## Warning

The v1.7.0 release has no macOS build. Do not use `scripts/install.sh` on macOS. Older macOS builds are untested.

This Fork achieves such low memory usages by making the CPU render the GUI, this may result in higher CPU usage on older CPUs (if you are on a CPU made in the last 10 years you shouldnt feel a difference)
