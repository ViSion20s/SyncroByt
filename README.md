<div align="center">

<img src="https://cdn.discordapp.com/attachments/1219848755986042891/1580881838291947591/9c5dc2a3-1d8b-4998-a404-86ecdf700d8f.png?ex=6b1d1671&is=6b1bc4f1&hm=1c65085c45f954ccf37f587f806614fa876c0cf52c42f5cf3623ff4607cac91c&" width="100%" alt="SyncroByt Banner" />

# SyncroByt

Real-time lyrics and live captions desktop overlay for Windows. SyncroByt extracts playback state and audio streams to render animated, album-adaptive typography seamlessly over your workspace or games.

[![Website](https://img.shields.io/badge/WEBSITE-SyncroByt.com-1A0B2E?style=for-the-badge&labelColor=0D0914&color=FFFFFF)](https://SyncroByt.com)

</div>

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

## License & Contact

© 2026 SyncroByt / AICE. All rights reserved.  
Website: [syncrobyt.com](https://syncrobyt.com) · Support: `Aice.krd@gmail.com`
