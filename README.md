# LyricPane

Live, synced lyrics and ambient visual player for **macOS**, **Linux**, **Windows**, and **Android**.

🌐 **Website:** https://mhnajafi7.github.io/LyricPane/  
📦 **Releases:** https://github.com/mhnajafi7/LyricPane/releases  
💬 **Feedback & Bug Reports:** https://github.com/mhnajafi7/LyricPane/issues

## Visual Modes (Free Edition v1.0)
- **Normal** — Full-bleed artwork with glass progress bar and 3-row spring-animated karaoke lyrics.
- **Stars** — Constellation-style word-by-word lyrics with glowing arcs and contextual emojis.
- **Big Words** — High-contrast kinetic typography synced to every line.
- **Terminal** — Retro CRT scanline console with live typewriter output.
- **Editorial** — Duotone poster layout with slow camera motion and magazine typography.

## LyricPane Pro (Coming Soon)
Built for studio setups and power users:
- **Deep Customization:** Custom RTL/LTR fonts, color accents, backdrop blur, scale, and motion tuning.
- **Quick Overlay:** Transparent, click-through lyrics floating over your active apps via global hotkey.
- **Target Display Selection:** Route the fullscreen stage independently to any external or secondary monitor.
- **Power-User Controls:** Custom global shortcuts, fine-grained timing presets, and extended studio tools.

## Installation & First-Run Notes

Download the latest installer for your platform from **[Releases](https://github.com/mhnajafi7/LyricPane/releases)**:

### macOS (Apple Silicon, macOS 13+)
1. Open `LyricPane-1.0.0-arm64.dmg` and drag **LyricPane.app** to **Applications**.
2. Since the free build is ad-hoc signed, clear the quarantine attribute once before launching:
   ```bash
   xattr -cr /Applications/LyricPane.app
   ```

### Linux (Ubuntu 22.04+, Debian 12+, Arch, Fedora)
- **Ubuntu / Debian / Mint / Pop!_OS:** Install via `apt` so WebKitGTK and emoji fonts are resolved automatically:
  ```bash
  sudo apt update && sudo apt install -y ./lyricpane_1.0.0_amd64.deb
  ```
- **Universal `.AppImage`:**
  ```bash
  chmod +x LyricPane_1.0.0_amd64.AppImage && ./LyricPane_1.0.0_amd64.AppImage
  ```
- **NVIDIA + Wayland note:** If the window appears blank, run with `WEBKIT_DISABLE_DMABUF_RENDERER=1 lyricpane`.

### Windows 10 / 11 (x64)
1. Run `LyricPane-1.0.0-x64-setup.exe` (per-user install under `%LOCALAPPDATA%`, no admin rights required).
2. If Windows SmartScreen appears on the unsigned binary, click **More info** → **Run anyway**.
3. Closing the main window minimizes LyricPane to the system tray at 0% CPU.

### Android (8.0+, arm64)
1. Download and install `LyricPane-free-android.apk` (allow installing unknown apps if prompted).
2. Complete the quick one-time setup prompt on first launch so LyricPane can detect active playback.

## Offline `.lrc` Lyrics, Sync Tip & Shortcuts

Place custom `Artist - Title.lrc` files in your platform's lyrics directory for instant offline priority:

- **macOS:** `~/Library/Application Support/LyricPane/Lyrics/`
- **Linux:** `~/.local/share/lyricpane/lyrics/`
- **Windows:** `%APPDATA%\LyricPane\lyrics\`

**Quick Sync Tip:** If a track is playing and the lyrics appear out of sync, simply **pause and resume playback once** to snap LyricPane right back into sync.

**Shortcuts:**
- `Cmd+L` (macOS) / `Ctrl+L` or `F11` (Linux & Windows): Toggle Fullscreen Stage Preview
- `Esc`: Exit Fullscreen Preview (controls auto-hide after 3.5 seconds of mouse inactivity)

## Privacy

Zero tracking, zero analytics, and zero desktop permissions (no Screen Recording, Microphone, or Accessibility access).
