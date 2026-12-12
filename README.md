<div align="center">

<img src="./build/icons/128x128.png" alt="Cine Media Player Icon" width="96" height="96" />

# Cine Media Player

### *Next-Gen Cinematic Media Player Engine for Linux Desktop & Web*

[![React 19](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-43.4-47848F?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.1-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Build .deb](https://img.shields.io/badge/Package-.deb%20(amd64)-A81D33?style=for-the-badge&logo=debian&logoColor=white)](./.github/workflows/build-deb.yml)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline-00E676?style=for-the-badge&logo=shield&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-FAD02C?style=for-the-badge&logo=open-source-initiative&logoColor=black)](./LICENSE)

<p align="center">
  <strong>A modern, high-performance desktop & web media player inspired by VLC and MPV — featuring zero-copy <code>media://</code> byte-range streaming, a Web Audio 200% pre-amp gain booster, 10-band equalizer, universal subtitle parser, MKV diagnostics, and automated Debian <code>.deb</code> builds.</strong>
</p>

[Live Preview](#-live-player-showcase) •
[Core Capabilities](#-core-capabilities) •
[Live Architecture](#-architecture--live-data-flow) •
[Audio DSP](#-web-audio-dsp--200-gain-pipeline) •
[Linux .deb & CI/CD](#-building--installing-deb-packages) •
[IPC API](#-electron-ipc-api-reference) •
[Hotkeys](#-keyboard-shortcuts--hotkeys)

</div>

---

## 🎬 Live Player Showcase

> Interactive animated preview of the Cine Media Player desktop workspace — frameless acrylic titlebar, `media://` HTTP 206 streaming indicator, live timeline with bookmark pins, subtitle overlay, and real-time 10-band audio equalizer.

<p align="center">
  <img src="./docs/assets/hero-live-player.svg" alt="Cine Media Player Live Showcase" width="100%" />
</p>

---

## ✨ Core Capabilities

### 🎞️ 1. Zero-Copy Media Engine & MKV Tooling
- **Custom `media://` Streaming Protocol**: Registers a privileged Electron protocol using `net.fetch()` with HTTP `206 Partial Content` byte-range forwarding (`src/main/fileSystem/mediaProtocol.ts`), allowing instant scrubbing across multi-gigabyte 4K files without loading them into RAM.
- **Broad Container & Codec Support**: Plays `mp4`, `mkv`, `webm`, `mov`, `avi`, `m4v`, `mpeg`, `mpg`, `ogv`, `ts`, `wmv`, `flv`, and `3gp` files.
- **MKV Inspector & Remux Diagnostics**: Built-in `mkvInspector.ts`, `mkvSubtitleParser.ts`, and `mkvRemuxer.ts` diagnose unsupported audio codecs or extract embedded Matroska subtitle tracks on the fly.
- **Precision Playback Controls**: Hardware-accelerated `fastSeek()`, dynamic playback speed (`0.25x` – `3.0x`), frame stepping, Picture-in-Picture (PiP), instant canvas video snapshots (`screenshot.ts`), and aspect-ratio modes (`contain`, `16:9`, `4:3`, `21:9`, `fill`).

### 🎧 2. Web Audio DSP & 200% Pre-Amp Gain
- **200% Volume Boost (`+6dB`)**: Intercepts `<video>` audio via `MediaElementAudioSourceNode` and routes it through a Web Audio `GainNode` (`0.0` to `2.0`).
- **10-Band Equalizer Modal**: Real-time frequency shaping across `60Hz`, `170Hz`, `310Hz`, `600Hz`, `1kHz`, `3kHz`, `6kHz`, `12kHz`, `14kHz`, and `16kHz`.
- **Built-in Presets**: `Flat`, `Cinema`, `Bass Boost`, `Vocal Enhancer`, `Night Mode (Quiet)`, and `Rock`.

### 💬 3. Universal Subtitle Engine & Live Sync
- **Formats Supported**: Parses `.srt`, `.vtt`, `.ass`, `.ssa`, `.sub`, and `.sbv` external subtitle tracks as well as embedded MKV tracks.
- **Custom Styling & Timing**: Adjust subtitle font family, size, text color, backdrop opacity, screen position (`bottom` / `center` / `top`), and millisecond sync offset.

### 🖥️ 4. Native Desktop & Linux Integration
- **Frameless Acrylic Titlebar**: Custom window drag region with Always-on-Top (`setAlwaysOnTop`) pin, minimize, maximize/restore, and close controls.
- **Display Sleep Prevention**: Uses Electron's `powerSaveBlocker` (`powerService.ts`) to keep the display awake during active playback and automatically release when paused or closed.
- **Single-Instance & CLI File Opening**: Double-clicking a media file or passing a file path on launch routes straight into the active player window (`app.requestSingleInstanceLock()`).
- **System Tray & Global Media Keys**: Background tray menu (`trayMenu.ts`) plus `MediaPlayPause`, `MediaNextTrack`, `MediaPreviousTrack`, and `MediaStop` global shortcuts.
- **100% Local Persistence**: Recursive library folder indexing, watch history JSON storage, resume prompts, and colored timeline bookmarks — zero cloud telemetry.

---

## 🧠 Architecture & Live Data Flow

Cine Media Player uses a strict three-tier **Electron + React 19** architecture with `contextIsolation: true` and `nodeIntegration: false`, plus an isomorphic fallback layer (`src/services/electronService.ts`) so the exact same UI runs natively in standard web browsers.

<p align="center">
  <img src="./docs/assets/architecture-live.svg" alt="Cine Media Player Live System Architecture" width="100%" />
</p>

### How It Works Under the Hood
1. **User Opens File or Folder**: `EmptyState` calls `window.electronAPI.openFileDialog()` / `openFolderDialog()` in desktop mode (or HTML5 `FileList` / drag-and-drop in web mode).
2. **Filesystem Indexing & URL Resolution**: `scanner.ts` recursively discovers supported video and subtitle files and converts native paths into `media://` URLs.
3. **Byte-Range Streaming**: When `<video>` requests `media:///path/to/movie.mkv`, `mediaProtocol.ts` translates it to a `file://` URL and streams only requested byte ranges via `net.fetch()`.
4. **State & Power Management**: Playback triggers `power:set-playing` (`powerSaveBlocker`) and periodically persists resume timestamps via `store:save-history`.

---

## 🎚️ Web Audio DSP & 200% Gain Pipeline

<p align="center">
  <img src="./docs/assets/audio-dsp-live.svg" alt="Cine Media Player Live Web Audio DSP Pipeline" width="100%" />
</p>

- **Signal Entry**: `useVideoPlayer.ts` attaches an `AudioContext` + `MediaElementAudioSourceNode` to the active `<video>` element.
- **10-Band Shaping**: `AudioEqualizerModal.tsx` exposes presets and custom sliders across 10 bands (`60Hz` to `16kHz`).
- **Pre-Amp Amplification**: `GainNode.gain.value` scales seamlessly between `0.0` (muted) and `2.0` (`200%` audio boost) for quiet media tracks.

---

## 📂 Project Structure

```text
cine-media-player/
├── .github/
│   └── workflows/
│       └── build-deb.yml              # Automated GitHub Actions .deb build & release
├── build/
│   ├── icon.png                       # Master 512x512 application icon
│   └── icons/                         # Linux hicolor PNG set (16..512px)
├── docs/
│   └── assets/                        # Live animated SVG architecture & showcase diagrams
├── public/
│   ├── icon.png                       # Runtime BrowserWindow icon
│   └── tray-icon.png                  # System tray icon (32x32)
├── src/
│   ├── main/                          # Electron Main Process (bundled to dist-electron/main.cjs)
│   │   ├── dialogs/nativeDialogs.ts   # OS file/folder pickers & notifications
│   │   ├── fileSystem/
│   │   │   ├── mediaProtocol.ts       # Custom media:// 206 byte-range streaming handler
│   │   │   └── scanner.ts             # Recursive directory & metadata scanner
│   │   ├── ipc/                       # Modular IPC handlers (file, power, store, update, window)
│   │   ├── menus/                     # Native appMenu.ts & trayMenu.ts
│   │   ├── services/                  # powerService, storeService, updateService, logger
│   │   ├── windows/mainWindow.ts      # Frameless BrowserWindow lifecycle & icon binding
│   │   └── main.ts                    # App bootstrap, single-instance lock & global media keys
│   ├── preload/                       # ContextBridge preload (bundled to dist-electron/preload.cjs)
│   │   ├── preload.ts                 # Safe window.electronAPI exposure
│   │   └── types.ts                   # Typed ElectronAPI contract
│   ├── components/                    # React 19 UI (VideoPlayer, Timeline, Playlist, Modals)
│   ├── hooks/                         # useVideoPlayer, useKeyboardShortcuts, useFullscreen
│   ├── services/electronService.ts    # Isomorphic Electron + Web browser bridge
│   ├── shared/                        # Shared IPC channel constants & TypeScript models
│   └── utils/                         # SRT/VTT/ASS/MKV parsers, MKV inspector/remuxer, screenshot
├── package.json                       # Scripts & electron-builder Linux .deb config
└── vite.config.ts                     # Vite 6 + React + Tailwind CSS v4 configuration
```

---

## 🚀 Building & Installing `.deb` Packages

<p align="center">
  <img src="./docs/assets/ci-deb-pipeline-live.svg" alt="Automated CI/CD & Linux Debian Build Pipeline" width="100%" />
</p>

### Prerequisites (Ubuntu / Debian)
```bash
sudo apt update
sudo apt install -y binutils dpkg fakeroot libgtk-3-0 libnotify4 libnss3 libxss1 libxtst6 xdg-utils libatspi2.0-0 libuuid1 libsecret-1-0 libgbm1
```

### 1. Local Development
```bash
# Install dependencies
npm install

# Run React UI in web mode (http://localhost:3000)
npm run dev

# Or run the full Electron desktop app locally
npm run build:electron
npm run electron
```

### 2. Build the Linux `.deb` Installer
```bash
# Typecheck first (optional)
npm run lint

# Build frontend, Electron main/preload, rebuild native deps, and package .deb
npm run build:linux
```

This generates:
```text
release/
├── cine-media-player_0.0.0_amd64.deb    # Debian / Ubuntu installer package
└── linux-unpacked/                      # Unpacked Electron binary & app.asar
```

### 3. Install, Launch, Inspect & Uninstall on Ubuntu / Debian
```bash
# Install the generated .deb package
sudo apt install ./release/cine-media-player_0.0.0_amd64.deb

# Launch from terminal (or search "Cine Media Player" in your app launcher)
cine-media-player

# Launch directly with a video file
cine-media-player /path/to/video.mkv

# Verify installed Debian package metadata
dpkg -l | grep cine-media-player

# Uninstall cleanly
sudo apt remove cine-media-player
```

### 4. Automated GitHub Actions `.deb` Workflow
The repository includes [`.github/workflows/build-deb.yml`](./.github/workflows/build-deb.yml), which automatically:
1. Triggers on pushes/PRs to `main` or `master`, `v*` version tags, and manual `workflow_dispatch`.
2. Installs `binutils`, `dpkg`, and `fakeroot` on `ubuntu-latest` with Node.js 22.
3. Runs `npm run lint` and `npm run build:linux`.
4. Verifies internal `.deb` metadata, desktop entry, and hicolor icons via `dpkg-deb -I` and `dpkg-deb -c`.
5. Uploads `cine-media-player-linux-amd64-deb` as a GitHub Actions artifact (and attaches the `.deb` directly to GitHub Releases on `v*` tags).

### Other Build Scripts
| Command | Output | Description |
| :--- | :--- | :--- |
| `npm run build` | `dist/` | Builds React + Vite frontend |
| `npm run build:electron` | `dist/` + `dist-electron/` | Compiles frontend, `main.cjs`, and `preload.cjs` |
| `npm run build:linux` | `release/*.deb` | Full production Linux `.deb` package build |
| `npm run dist:appimage` | `release/*.AppImage` | Portable Linux AppImage build |
| `npm run dist:linux` | `release/*` | Builds `.deb`, `AppImage`, and `.tar.gz` |
| `npm run dist:win` | `release/*.exe` | Windows NSIS installer |
| `npm run dist:mac` | `release/*.dmg` | macOS DMG package |
| `npm run lint` | — | Runs `tsc --noEmit` typechecking |

---

## 🔌 Electron IPC API Reference

The preload script (`src/preload/preload.ts`) exposes a strictly typed `window.electronAPI` interface (`src/preload/types.ts`):

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `getAppInfo()` | `Promise<AppInfo>` | Returns app name, version, Electron/Node/Chromium versions |
| `openFileDialog(options?)` | `Promise<OpenFileDialogResult>` | Native OS video/subtitle file picker |
| `openFolderDialog(options?)` | `Promise<OpenFolderDialogResult>` | Native OS directory picker + recursive media scan |
| `scanDirectory(folderPath)` | `Promise<DirectoryScanResult>` | Recursively indexes media files inside a directory |
| `getFileInfo(filePath)` | `Promise<MediaFileInfo \| null>` | Resolves file size, extension, and `media://` stream URL |
| `getMediaUrl(filePath)` | `Promise<string>` | Converts local file path to `media://` URI |
| `readSubtitleFile(filePath)` | `Promise<string>` | Reads `.srt`/`.vtt`/`.ass` file contents from disk |
| `minimizeWindow()` / `maximizeWindow()` / `closeWindow()` | `Promise<void>` | Controls frameless `BrowserWindow` state |
| `setAlwaysOnTop(flag)` / `getAlwaysOnTop()` | `Promise<boolean>` | Pins/unpins floating player window |
| `setPlayingState(isPlaying)` | `Promise<void>` | Enables/disables OS `powerSaveBlocker` |
| `getWatchHistory()` / `saveWatchHistory(item)` | `Promise<WatchHistoryItem[] \| WatchHistoryItem>` | Local JSON playback history & resume timestamps |
| `getLibraryFolders()` / `addLibraryFolder()` / `removeLibraryFolder()` | `Promise<LibraryFolder[] \| LibraryFolder \| void>` | Persistent local media library directories |
| `onFileOpened(cb)` / `onMenuAction(cb)` | `() => void` | Main-to-renderer event listeners with unsubscribe cleanup |

---

## ⌨️ Keyboard Shortcuts & Hotkeys

| Shortcut | Action |
| :---: | :--- |
| <kbd>Space</kbd> / <kbd>K</kbd> | Play / Pause |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek Backward / Forward (default `10s`, <kbd>Shift</kbd>: `30s`, <kbd>Ctrl/Cmd</kbd>: `60s`) |
| <kbd>J</kbd> / <kbd>L</kbd> | Seek Backward / Forward `10s` |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Volume Up / Down (`+5%` / `-5%`, up to `200%` when boost is active) |
| <kbd>M</kbd> | Toggle Mute (<kbd>Shift</kbd> + <kbd>M</kbd>: Toggle Bookmarks panel) |
| <kbd>F</kbd> | Toggle Fullscreen |
| <kbd>P</kbd> | Toggle Picture-in-Picture (<kbd>Shift</kbd> + <kbd>P</kbd>: Previous Video) |
| <kbd>N</kbd> | Next Video in Playlist |
| <kbd>C</kbd> | Toggle Subtitles On / Off |
| <kbd>S</kbd> | Cycle Playback Speed (<kbd>Shift</kbd> + <kbd>S</kbd>: Capture Video Snapshot) |
| <kbd>A</kbd> | Cycle Aspect Ratio (`contain`, `16:9`, `4:3`, `21:9`, `fill`) |
| <kbd>B</kbd> | Add Timestamp Bookmark (<kbd>Shift</kbd> + <kbd>B</kbd>: Toggle 200% Audio Boost) |
| <kbd>O</kbd> | Open Local File Picker |
| <kbd>?</kbd> | Open Keyboard Shortcuts Reference |
| <kbd>Esc</kbd> | Dismiss Modals / Context Menus / Exit Fullscreen |

---

## 🛠️ Troubleshooting

<details>
<summary><strong>1. Why is audio silent on certain MKV files?</strong></summary>

Some MKV files use proprietary surround codecs (such as DTS or Dolby TrueHD) that Chromium's stock media pipeline does not decode natively. Use the built-in **MKV Diagnostics Modal** inside the player to inspect audio tracks or remux supported streams (`AAC`, `OPUS`, `FLAC`, `MP3`, `Vorbis`).
</details>

<details>
<summary><strong>2. Sandbox error when launching on Ubuntu 24.04+</strong></summary>

The `.deb` package automatically installs an AppArmor profile (`/etc/apparmor.d/cine-media-player`) via `postinst` on Ubuntu 24+ and configures `chrome-sandbox` permissions if user namespaces are unavailable. If running unpackaged binaries directly from `release/linux-unpacked/`, pass `--no-sandbox` if your kernel restricts unprivileged user namespaces.
</details>

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for full details.

```text
Copyright (c) 2026 Cine Media Player Contributors
```
