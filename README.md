# SyncroByt

Real-time lyrics and live captions desktop overlay for Windows. SyncroByt extracts playback state and audio streams to render animated, album-adaptive typography seamlessly over your workspace or games.

---

## Core Features

* **Real-Time Lyric Synchronization:** Pulls live track metadata and time-synced lyrics directly from **Spotify** and **Apple Music** via Windows System Media Transport Controls (GSMTC).
* **Adaptive Visual Styling:** Dynamically samples active album artwork to theme typography, glow accents, and animations in real time across multiple selectable visual presets.
* **Live Captions & Game Subtitles:** Captures isolated Windows application audio loopback to generate real-time Speech-to-Text (STT) subtitles for media and PC games without relying on on-screen OCR.
* **Safe Out-of-Process Overlay:** Runs strictly as an external, click-through transparent desktop window—no memory reading, DLL injection, or anti-cheat interference.

---

## Tech Stack & Architecture

| Layer | Technology |
| :--- | :--- |
| **UI Framework** | Windows Presentation Foundation (WPF) |
| **Graphics & Animation** | SkiaSharp (Hardware-accelerated 2D rendering) |
| **Media & Capture** | Windows System Media Transport Controls (GSMTC) & Windows Graphics/Audio Capture |
| **Speech Recognition** | Isolated Process Audio Loopback STT Pipeline |

---

## Getting Started

### System Requirements
* **OS:** Windows 10 (version 1903 or later) or Windows 11
* **Supported Players:** Spotify Desktop, Apple Music for Windows
* **Display:** Borderless Windowed or Windowed mode recommended for full-screen game overlays

### Installation & Setup
1. Download the latest installer package from [syncrobyt.com](https://syncrobyt.com).
2. Run the setup executable and grant audio capture permissions when prompted (required for Live Captions).
3. Launch **Spotify** or **Apple Music** and start playing a track—SyncroByt will automatically detect the session and display synced lyrics.
4. Use the system tray icon or global hotkey to switch visual styles, toggle Live Captions mode, or lock overlay positioning.

---

## Current Status: Beta Trial
SyncroByt is currently in an active **2-week closed beta** for its initial cohort of 40 testers. Feedback on lyric timing accuracy, SkiaSharp frame pacing, and game-isolated STT latency can be submitted directly through the in-app tray menu.

---

## License & Contact
© 2026 SyncroByt / AICE. All rights reserved.  
Website: [syncrobyt.com](https://syncrobyt.com) · Support: `Aice.krd@gmail.com`
