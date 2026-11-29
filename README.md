<div align="center">
  <h1>BitChord (SS Edition)</h1>
  <p><strong>A fast, native YouTube Music desktop client for Windows — rebuilt in Rust.</strong></p>
  <p>Maintained by <strong>Simar Sabharwal (SS)</strong>. Built with egui and rodio. No Electron, no embedded browser player, and light on system resources.</p>

  <p>
    <a href="https://github.com/SimarSabharwal/bitchord-rev/releases/latest"><img src="https://img.shields.io/github/v/release/SimarSabharwal/bitchord-rev?style=flat-square&color=a855f7&labelColor=0d1117" alt="Latest release"></a>
    <a href="https://github.com/SimarSabharwal/bitchord-rev/releases"><img src="https://img.shields.io/github/downloads/SimarSabharwal/bitchord-rev/total?style=flat-square&color=a855f7&labelColor=0d1117" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/platform-Windows%20(.exe)-blue?style=flat-square&labelColor=0d1117" alt="Platform: Windows (.exe)">
    <a href="LICENSE"><img src="https://img.shields.io/github/license/SimarSabharwal/bitchord-rev?style=flat-square&color=333&labelColor=0d1117" alt="License: GPL-3.0"></a>
  </p>

  <p>
    <a href="https://github.com/SimarSabharwal/bitchord-rev/releases/latest">Download (.EXE)</a> ·
    <a href="#features">Features</a> ·
    <a href="#installation-windows">Installation</a> ·
    <a href="#building-from-source">Build from source</a>
  </p>
</div>

> **Notice:** This repository is forked from [LoserDenji/Bitchord-Desktop-Revived](https://github.com/LoserDenji/Bitchord-Desktop-Revived). All upstream lineage traces back to [ytm-rs](https://github.com/grapedjuice/ytm-rs) by grapedjuice and [BitChord-PC-Continued](https://github.com/jackychan4891/BitChord-PC-Continued). It is maintained and continued by **Simar Sabharwal (SS)** with a focus on Windows native executable builds (.exe).

> BitChord is an independent, unofficial client. It is not affiliated with, endorsed by, or connected to YouTube, Google, or Apple.

## Features

**Playback**
- **YouTube Music, natively** — search, browse, albums, playlists, artist pages, radio, mixes, charts and library.
- **Lossless / Hi-Res Lossless / Dolby Atmos** — play higher-quality copies from configured hi-res addon sources when a matching copy is available, with YouTube audio as fallback.
- **Quality controls in the player** — view active audio quality, prefer Dolby Atmos when available, and toggle quality from the player menu.
- **Automix and crossfade** — DJ-style transitions between songs with seamless mixing.
- **Playback speed** — adjust playback speed from 0.5× to 2× with pitch-corrected audio and synced lyrics.
- **Queue and playback controls** — shuffle, repeat, autoplay, song radio, next-track prefetch, volume normalization, and output device selection.
- **Downloads** — cache and save songs for offline playback.

**Lyrics and interface**
- **Synced lyrics** — timed lyrics with provider fallbacks, timing controls, romanization and translation options.
- **Native Rust desktop UI** — fast egui/rodio interface with Windows media controls (SMTC), system tray integration, and background notifications.
- **Discord Rich Presence** — display what you’re listening to directly on Discord.
- **Last.fm scrobbling** — connect your Last.fm account in Settings.

**Accounts and library**
- **Google sign-in** — unlock your YouTube Music feed, likes, playlists, history and recommendations.
- **Library and uploads** — access saved music and uploaded tracks.
- **Listen Together / jams** — start or join a shared listening session.
- **Spotify transfer** — bring playlists and liked music over from Spotify.

## Installation (Windows)

All releases are provided as Windows executables (`.exe`).

Download the latest build from [Releases](https://github.com/SimarSabharwal/bitchord-rev/releases/latest):

- **Setup Installer (`.exe`)** — download `bitchord-setup-<version>.exe` (or `-arm64.exe` for Windows on ARM), run the installer, and launch BitChord from your Start menu or desktop shortcut.
- **Portable Version** — download `bitchord-portable-<version>.zip`, extract it to any folder, and run `bitchord.exe`. All settings will be saved locally inside a `data/` folder next to the executable.

*Note: If Windows SmartScreen prompts on an unsigned build, click **More info → Run anyway**.*

## Building from Source

Prerequisites: [Rust toolchain](https://rustup.rs/) (Windows MSVC).

```sh
git clone https://github.com/SimarSabharwal/bitchord-rev.git
cd Bitchord-Desktop-Revived
cargo build --release
```

The compiled binary will be located at:
```
target\release\bitchord.exe
```

To package the Inno Setup installer:
```powershell
iscc /DAppVersion="2.0.2" installer\bitchord.iss
$env:BITCHORD_INNO_SETUP = (Resolve-Path installer\Output\bitchord-payload-2.0.2.exe).Path
rustc --edition 2024 -O installer\launcher.rs -o installer\Output\bitchord-setup-2.0.2.exe
```

## Logs & Diagnostics

The app writes logs next to its settings folder:
- **Installed**: `%APPDATA%\bitchord\data\bitchord.log`
- **Portable**: `data\bitchord.log` (beside `bitchord.exe`)

CLI launch flags:
- `bitchord.exe --show` — bring an existing running window to foreground.
- `bitchord.exe --no-tray` — exit completely on window close instead of minimizing to tray.

## Contributing

Bug reports and pull requests are welcome. Please open an issue on the [GitHub Issues](https://github.com/SimarSabharwal/bitchord-rev/issues) page.

## License

BitChord is free and open-source software licensed under [GPL-3.0](LICENSE).

## Acknowledgements

BitChord (SS Edition) stands on the shoulders of open-source projects and contributors:

- **[LoserDenji/Bitchord-Desktop-Revived](https://github.com/LoserDenji/Bitchord-Desktop-Revived)** — repository fork base.
- **[ytm-rs](https://github.com/grapedjuice/ytm-rs) by [grapedjuice](https://github.com/grapedjuice)** — original playback engine, UI core, and architectural foundation.
- **[BitChord-PC-Continued](https://github.com/jackychan4891/BitChord-PC-Continued) by [jackychan4891](https://github.com/jackychan4891)** — desktop continuation and styling.
- **[BitChord for Android](https://github.com/kushagrasinghx/BitChord) by kushagrasinghx** — Liquid Glass icon and Listen Together relay architecture.
- **[nxfu](https://github.com/nxfu)** — Discord Rich Presence integration card.
- **[egui](https://github.com/emilk/egui)** and **[rodio](https://github.com/RustAudio/rodio)** maintainers.
