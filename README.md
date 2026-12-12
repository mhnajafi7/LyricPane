# LyricPane

<!-- STAR_BANNER_START -->
<p align="center">
  <a href="https://github.com/mhnajafi7/LyricPane">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/star-banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="docs/assets/star-banner-light.svg">
      <img alt="If you like LyricPane, a star on GitHub helps others find it." src="docs/assets/star-banner-light.svg" width="820">
    </picture>
  </a>
</p>
<!-- STAR_BANNER_END -->

**Synced lyrics for whatever you're playing.**  
Five full-screen styles for Spotify, Apple Music, YouTube & YouTube Music (Chrome, Safari, Firefox, Brave), VLC and other local players. Free, no login. For macOS (Apple Silicon), Windows and Linux, with local `.lrc` files and right-to-left lyrics.

**LyricPane is closed source.** This repository holds the website, documentation and issue tracker, with downloads under Releases. It does not contain the app's source code.

🌐 **Website:** https://mhnajafi7.github.io/LyricPane/  
📦 **Releases:** https://github.com/mhnajafi7/LyricPane/releases  
📝 **Changelog:** https://github.com/mhnajafi7/LyricPane/blob/main/CHANGELOG.md  
💬 **Feedback & Bug Reports:** https://github.com/mhnajafi7/LyricPane/issues

<!-- PREVIEW_GALLERY_START -->
<p align="center">
  <img src="docs/assets/media/studio.jpg" alt="LyricPane Studio window on macOS" width="880" />
</p>

## Visual Modes (Free Edition v1.0)

| Normal | Stars | Big Words |
| :---: | :---: | :---: |
| ![Normal mode](docs/assets/media/mode-normal.jpg) | ![Stars mode](docs/assets/media/mode-stars.jpg) | ![Big Words mode](docs/assets/media/mode-big.jpg) |

| Terminal | Editorial |
| :---: | :---: |
| ![Terminal mode](docs/assets/media/mode-terminal.jpg) | ![Editorial mode](docs/assets/media/mode-editorial.jpg) |
<!-- PREVIEW_GALLERY_END -->

- **Normal** — Full-bleed artwork, glass scrubber, and 3-row spring-animated lyrics tuned for LTR and RTL scripts.
- **Stars** — Deterministic starfield paths with glowing Bézier arcs linking each sung word and subtle contextual emojis.
- **Big Words** — High-contrast, room-scale word emphasis with clean RTL/LTR line shaping.
- **Terminal** — Retro CRT scanline console with live typewriter output and bidirectional text support.
- **Editorial** — Duotone cover plate with gentle spring camera drift and magazine serif typography.

## Download v1.0.0

| Platform | Download |
| :-- | :-- |
| **macOS** | [![Download LyricPane for macOS](docs/assets/btn-macos.svg)](https://github.com/mhnajafi7/LyricPane/releases/download/v1.0.0/LyricPane-1.0.0-arm64.dmg) |
| **Windows** | [![Download LyricPane for Windows](docs/assets/btn-windows.svg)](https://github.com/mhnajafi7/LyricPane/releases/download/v1.0.0/LyricPane_1.0.0_x64-setup.exe) |
| **Linux** (Debian / Ubuntu) | [![Download LyricPane for Linux (.deb)](docs/assets/btn-linux-deb.svg)](https://github.com/mhnajafi7/LyricPane/releases/download/v1.0.0/lyricpane_1.0.0_amd64.deb) |
| **Linux** (any distro) | [![Download LyricPane for Linux (.AppImage)](docs/assets/btn-linux-appimage.svg)](https://github.com/mhnajafi7/LyricPane/releases/download/v1.0.0/lyricpane_1.0.0_amd64.AppImage) |

Checksums: [SHA256SUMS.txt](https://github.com/mhnajafi7/LyricPane/releases/download/v1.0.0/SHA256SUMS.txt) · All versions: [Releases](https://github.com/mhnajafi7/LyricPane/releases)

## Installation & First-Run Notes

### macOS (Apple Silicon M1+ only, macOS 13+)
1. Open `LyricPane-1.0.0-arm64.dmg` and drag **LyricPane.app** into **Applications**.
2. Launch **LyricPane**, dismiss the first-run prompt, then go to **System Settings → Privacy & Security → Open Anyway**.
3. Fallback via Terminal if needed:
```bash
xattr -dr com.apple.quarantine /Applications/LyricPane.app
```

### Linux (`x86_64` / `amd64`)
- **Ubuntu 22.04+ / Debian 12+ / Mint / Pop!_OS:**
```bash
sudo apt update && sudo apt install -y ./lyricpane_1.0.0_amd64.deb
```
- **Universal `.AppImage`:**
```bash
chmod +x lyricpane_1.0.0_amd64.AppImage && ./lyricpane_1.0.0_amd64.AppImage
```
- **NVIDIA + Wayland note:** If the window renders blank, launch with `WEBKIT_DISABLE_DMABUF_RENDERER=1 lyricpane` (or `WEBKIT_DISABLE_DMABUF_RENDERER=1 ./lyricpane_1.0.0_amd64.AppImage` for AppImage).

### Windows 10 / 11 (`x64`)
1. Run `LyricPane_1.0.0_x64-setup.exe` (per-user install under `%LOCALAPPDATA%`, no admin rights required).
2. If Windows SmartScreen appears on the unsigned binary, click **More info → Run anyway**.
3. Closing the main window minimizes LyricPane to the system tray at near-zero idle CPU.

## Privacy — What Leaves Your Device
- **Never sent:** No microphone or system audio, no music account credentials, and no analytics. LyricPane doesn't build or upload a listening history.
- **Minimal access:** LyricPane requires no microphone, screen recording, or accessibility permissions.
- **Local-first lookup:** Matching local `.lrc` files are always used first. Only when needed is basic track metadata (title, artist, album, and duration) used online to fetch synced lyrics and cover artwork.
- **Update checks:** Lightweight periodic check for the latest release number only—updates are always downloaded manually.

## Offline `.lrc` Lyrics, Sync Tip & Shortcuts

Place custom `Artist - Title.lrc` files in your platform's lyrics directory for instant offline priority:
- **macOS:** `~/Library/Application Support/LyricPane/Lyrics/`
- **Linux:** `~/.local/share/lyricpane/Lyrics/`
- **Windows:** `%LOCALAPPDATA%\LyricPane\Lyrics\`

**Quick Sync Tip:** If a track is playing and the lyrics appear out of sync, simply **pause and resume playback once** to snap LyricPane right back into sync.

**Shortcuts:**
- `Cmd+L` (macOS) / `Ctrl+L` or `F11` (Linux & Windows): Toggle Fullscreen Stage Preview
- `Esc`: Exit Fullscreen Preview (HUD controls auto-hide after 3.5 seconds of mouse inactivity)

## Uninstall
- **macOS:** Quit LyricPane and move `LyricPane.app` from Applications to the Trash.
- **Linux:** Run `sudo apt remove lyricpane` (or delete the `.AppImage` file).
- **Windows:** Uninstall via **Settings → Apps → Installed apps → LyricPane**.

## LyricPane Pro (Coming Soon)
Built for studio setups and power users:
- **Mode Customization:** Tune each mode with custom LTR/RTL fonts, color accents, text scale, backdrop blur, timing offset, and motion speed.
- **Target Display Selection:** Route the fullscreen stage independently to any external, secondary, or TV display.
- **Lyrics Translation:** Live translated lines displayed alongside the original synced lyrics.
