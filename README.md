<p align="center">
  <strong>🌐 Language:</strong>
  <strong>English</strong> •
  <a href="./README.pt-BR.md">Português (Brasil)</a> •
  <a href="./README.es.md">Español</a>
</p>

<p align="center">
  <img src="screenshots/banner-showcase.png" alt="VibeHKTask — Multi-Device Liquid Glass Showcase" width="100%" />
</p>

<h1 align="center">VibeHKTask</h1>

<p align="center">
  <strong>Native Client (iOS • iPadOS • macOS • watchOS • Windows) and Companion App for Windows PC with Vibepollo + MoonlightCore</strong>
</p>

<p align="center">
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.18"><img src="https://img.shields.io/badge/Version-0.0.18-00d4ff?style=flat-square" alt="Version 0.0.18" /></a>
  <img src="https://img.shields.io/badge/Platforms-iOS%2026%20%7C%20iPadOS%2026%20%7C%20macOS%2026%20%7C%20watchOS%20%7C%20Windows%2011-blue?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/UI-SwiftUI%20%26%20WinUI%203%20Liquid%20Glass-7c3aed?style=flat-square" alt="Liquid Glass" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20MoonlightCore-10b981?style=flat-square" alt="Vibepollo + MoonlightCore" />
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Host"><img src="https://img.shields.io/badge/Host-VibeHKTask--Host-f59e0b?style=flat-square" alt="VibeHKTask Host" /></a>
  <img src="https://img.shields.io/badge/License-BSD%203--Clause-lightgrey?style=flat-square" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.18"><strong>⬇️ Download v0.0.18</strong></a> •
  <a href="#-installation"><strong>📲 Installation Guide</strong></a> •
  <a href="#-in-action"><strong>🎬 In Action</strong></a> •
  <a href="./CHANGELOG.md"><strong>📋 Changelog</strong></a>
</p>

---

**VibeHKTask** isn't just another Moonlight client. It works together with **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** on Windows to turn your iPhone, iPad, Mac, and Apple Watch into a complete PC remote: wake your machine over Wake-on-LAN, launch games straight into the right resolution/FPS/HDR profile, control Spotify and volume from the Dynamic Island, use your iPhone as a 120 Hz trackpad outside the stream, and switch devices without closing your game.

---

## ⚡ What VibeHKTask does that no other Sunshine/Vibepollo fork does

| Feature | Moonlight / Standard Forks | VibeHKTask + Host |
| :--- | :--- | :--- |
| **📊 Hub & In-Game Telemetry** | Basic network/decode stats only inside the stream | CPU, GPU, VRAM, temperature, watts, FPS, frametime, and disk space in the Hub and in a discreet in-game pill |
| **🎵 Media in Dynamic Island / Control Center** | Not supported | Spotify and Windows media players natively integrated with Lock Screen, Control Center, and Dynamic Island |
| **🖱️ 120 Hz Trackpad + Keyboard outside stream** | Only works while a video session is open | Full ProMotion 120 Hz trackpad (drag, right-click, 2-finger scroll) and keyboard without opening video |
| **🔄 Seamless Handoff + Virtual Display + Restore** | Manual close & reopen; risk of getting stuck on the virtual monitor | Switch Mac → iPad → iPhone without closing the game, adjusting resolution/FPS/HDR on demand with a safe **Restore Displays** button |
| **✨ Live RTX HDR** | Must be configured beforehand or requires restart | Toggle RTX HDR in real time during an active session |
| **🔐 In-App Daemon & PIN Control** | Requires opening the host web UI in a browser | Start, stop, restart Vibepollo, pair clients with a 4-digit PIN, and disconnect sessions directly from the app |
| **🎮 3-State HUD + Multitouch Xbox** | Fixed bar or simple buttons | Hideable HUD (full, repositionable floating button, or 100% hidden) + UIKit multitouch Xbox controller respecting safe area/notch |
| **🖥️ macOS Locked Retina 1:1 Fullscreen** | Regular window with title bar and approximate scaling | Locked fullscreen with no accidental drag, hidden local cursor aligned 1:1, and native Retina video with zero frame queue |
| **🛡️ UAC / Winlogon Input** | Gets stuck on administrator prompts or lock screen | Touch, trackpad, scroll, and keyboard keep working on Windows UAC and logon screens |
| **📡 UDP `instanceId` Discovery + Hybrid Route** | Breaks on IP change or requires manual host switching | DHCP-proof UDP (`8764`) discovery and transparent switching between LAN and Tailscale (`Auto → LAN → Tailscale`) over HTTPS/TLS |
| **⌚ Apple Watch Companion** | Not supported | Native Apple Watch app (`VibeHTask Watch`) for PC status, media, power, and quick actions on your wrist |
| **📱 Dedicated Devices Tab & 6-Tab Liquid Glass Bar** | Scattered client settings or standard 5-tab `More` menu | Unified floating 6-tab Liquid Glass bar (`Home`, `Stream`, `Control`, `Media`, `Devices`, `System`) with 120 Hz ProMotion scroll, PIN pairing, and full Vibepollo/Host client permissions |
| **🕹️ CoverFlow 3D Liquid Glass & Console Audio** | Basic 2D app grid | Full 3D fan CoverFlow at 120 Hz with dynamic frosted-blur cover backdrop, auto-launch when starting with a controller connected, persistent L2 disk cover cache (`ETag`/`304`), ambient loop music & console SFX |
| **🎮 100% Controller-Friendly Navigation + Universal HUD Combo** | Touch/mouse only outside games | Navigate all 6 tabs, CoverFlow, and every menu/sheet with Xbox, PlayStation, Nintendo, or generic controllers using pure Liquid Glass focus indicators; press **`LB + RB + Menu`** (`L1 + R1 + Options` / `L + R + +`) to reveal and navigate the in-stream HUD (even when hidden) |

---

## 🕹️ CoverFlow 3D Mode (Controller-Friendly)

Launch **VibeHKTask** with a physical controller connected and it opens straight into **CoverFlow 3D Mode** — a fluid 120 Hz Liquid Glass carousel with dynamic frosted-blur game art, ambient console audio, sound effects, persistent local cover caching, and full gamepad navigation across every menu, sheet, and the in-stream HUD (**`LB + RB + Menu`** / **`L1 + R1 + Options`**).

<p align="center">
  <img src="screenshots/iphone-coverflow.png" alt="VibeHKTask CoverFlow 3D Liquid Glass Mode" width="88%" />
</p>

<p align="center">
  <sub><i>CoverFlow 3D on iPhone in Landscape with real Vibepollo library artwork, frosted-blur backdrop, adaptive PlayStation glyphs, and Liquid Glass HUD</i></sub>
</p>

---

## 🎬 In Action

<p align="center">
  <img src="screenshots/gifs/iphone-hub-tour.gif" alt="iPhone Liquid Glass Tour" width="24%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ipad-multitask.gif" alt="iPad Landscape Liquid Glass" width="38%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ingame-hud.gif" alt="3-State HUD and Xbox Controller (Mockscreen)" width="34%" />
</p>

<p align="center">
  <sub><i>Left: Liquid Glass scrolling and refraction on iPhone • Center: iPad in Landscape (Home, Media 50/50, Control, System) • Right: 3-state HUD and multitouch Xbox controller</i></sub>
</p>

---

## 📸 Screenshots

> All screenshots below showcase the **Liquid Glass** interface of **VibeHKTask** on each device.

### iPhone
| Home | Stream & Catalog | In-Game (HUD & Xbox) | Media | System & Network |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/iphone-home.png" alt="iPhone Home" width="175" /> | <img src="screenshots/iphone-stream.png" alt="iPhone Stream & Catalog" width="175" /> | <img src="screenshots/iphone-ingame.png" alt="iPhone In-Game" width="175" /> | <img src="screenshots/iphone-media.png" alt="iPhone Media" width="175" /> | <img src="screenshots/iphone-network.png" alt="iPhone System & Network" width="175" /> |

### iPad
| Home | Media (50% / 50%) | Control (Full Width) |
| :---: | :---: | :---: |
| <img src="screenshots/ipad-home.png" alt="iPad Home" width="280" /> | <img src="screenshots/ipad-media.png" alt="iPad Media" width="280" /> | <img src="screenshots/ipad-control.png" alt="iPad Control" width="280" /> |

### macOS & Apple Watch
| macOS Hub | watchOS Companion |
| :---: | :---: |
| <img src="screenshots/macos-home.png" alt="macOS Hub Liquid Glass" width="540" /> | <img src="screenshots/watchos-home.png" alt="watchOS Companion" width="190" /> |

### Windows (WinUI 3 + Win2D Liquid Glass)
| Windows Hub | Windows CoverFlow 3D |
| :---: | :---: |
| <img src="screenshots/windows-home.png" alt="Windows Hub Liquid Glass" width="440" /> | <img src="screenshots/windows-coverflow.png" alt="Windows CoverFlow 3D" width="440" /> |
| **Windows Media** | **Windows Control (120 Hz)** |
| <img src="screenshots/windows-media.png" alt="Windows Media" width="440" /> | <img src="screenshots/windows-control.png" alt="Windows Control" width="440" /> |

---

## 📋 Requirements

- **iPhone / iPad**: iOS / iPadOS `26.0+`
- **Mac**: macOS `26.0+` (Apple Silicon or Intel)
- **Windows Client**: Windows `10 / 11` (x64)
- **Apple Watch** *(optional)*: watchOS `26.0+` (automatically installed alongside the iPhone app)
- **Windows PC**: **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** running on Windows with **Vibepollo** configured

---

## 📲 Installation

Download the official release binaries from the releases page:
👉 **[VibeHKTask Releases — v0.0.18](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.18)**

---

### 🪟 Windows (`VibeHKTask-Windows-Setup-v0.0.18.exe`)

1. Download **`VibeHKTask-Windows-Setup-v0.0.18.exe`** from the [v0.0.18 release page](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.18).
2. Run the installer (self-contained WinUI 3 + .NET 9 + `MoonlightCoreWin.dll`, no extra runtime setup required).
3. Launch **VibeHKTask** from the Desktop or Start Menu shortcut — UDP (`8764`) auto-discovery finds your Host automatically and prompts TOFU confirmation for self-signed HTTPS certificates.

---

### 🖥️ macOS (`VibeHKTask-macOS-v0.0.18.zip`)

1. Download **`VibeHKTask-macOS-v0.0.18.zip`** from the [v0.0.18 release page](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.18).
2. Double-click the `.zip` to extract it and drag **`VibeHTask.app`** into **`/Applications`**.
3. Since the app is distributed outside the Mac App Store without Apple notarization, Gatekeeper may block the first launch. To allow it:
   - **Via Finder**: **Right-click** (or `Control + click`) `/Applications/VibeHTask.app` → **Open** → confirm **Open**. *(On macOS Sequoia/Tahoe, if only "Move to Trash" appears, go to **System Settings → Privacy & Security**, scroll down to the `VibeHTask` notice, and click **Open Anyway**).*
   - **Or via Terminal** *(fastest)*:
     ```bash
     xattr -cr /Applications/VibeHTask.app
     ```
4. On first launch, allow the **Local Network** permission when macOS prompts.

---

### 📱 iOS / iPadOS (`VibeHKTask-iOS-v0.0.18.ipa`)

The **`VibeHKTask-iOS-v0.0.18.ipa`** bundle already includes the embedded **Apple Watch (`VibeHTask Watch`)** app.

> ℹ️ **Bundle ID migration (`v0.0.16+`)**: the package identifier is now **`com.huntertech.VibeHTask`** (Watch: `com.huntertech.VibeHTask.watchkitapp`). If updating from an older build (`com.reinaldolopes.VibeHTask`), it installs as a new app and requires authenticating with the Host once on first launch.

Choose any sideloading method below:

#### Option 1: Sideloadly (Windows or Mac — easiest to get started)
1. Install [Sideloadly](https://sideloadly.io/) on Windows or Mac and connect your iPhone/iPad via USB cable (or Wi-Fi if already paired).
2. Download **`VibeHKTask-iOS-v0.0.18.ipa`** and drag it into the Sideloadly window.
3. Enter your **Apple ID** (free accounts expire every **7 days**; paid Apple Developer accounts last **1 year**).
4. Click **Start** and wait for installation to finish.
5. On your iPhone/iPad, go to **Settings → General → VPN & Device Management**, tap your Apple ID under *Developer App*, and tap **Trust**.

#### Option 2: SideStore / AltStore (automatic refresh without PC)
1. Set up [SideStore](https://sidestore.io/) (recommended — works directly on iPhone without a PC after initial setup) or [AltStore](https://altstore.io/) on your device.
2. Download **`VibeHKTask-iOS-v0.0.18.ipa`** in Safari / Files app on your iPhone or iPad.
3. Open **SideStore** (with WireGuard/StosVPN enabled) or **AltStore**, go to **My Apps**, tap **`+`**, and select the downloaded `.ipa`.
4. The app will be signed and installed directly on your device with automatic refresh before the 7-day expiry.

#### Option 3: Feather (on-device signing with custom certificate)
1. If you use your own `.p12` + `.mobileprovision` developer certificate in [Feather](https://github.com/khcrysalis/Feather), import **`VibeHKTask-iOS-v0.0.18.ipa`** into your Feather library.
2. Sign it using your certificate and tap **Install** to install directly on iOS/iPadOS.

#### Option 4: iLoader (Windows or Mac)
1. Download and open **iLoader** on your computer with your iPhone/iPad connected.
2. Load **`VibeHKTask-iOS-v0.0.18.ipa`**, enter your signing credentials, and start the installation.
3. If this is your first free-account signature, trust the profile under **Settings → General → VPN & Device Management**.

> ⚠️ **Required permission on first launch:** when opening **VibeHKTask** for the first time on iOS or iPadOS, **tap Allow for "Local Network"**. Without this permission, the app cannot discover your PC via UDP (`8764`) or connect over LAN or Tailscale.

---

## 🙏 Credits & Acknowledgments

**VibeHKTask** is made possible by the open-source community that built the foundation of modern game streaming:

- **[Moonlight](https://github.com/moonlight-stream)** (`moonlight-common-c` & `moonlight-ios`) — client protocol, RTSP/ENet transport, remote input, and low-latency decoding (`MoonlightCore`).
- **[Sunshine](https://github.com/LizardByte/Sunshine)** (LizardByte) — the open-source server that started this entire ecosystem.
- **[Apollo](https://github.com/ClassicOldSong/Apollo)** (ClassicOldSong) — integrated virtual display, per-client permissions, and foundation for modern forks.
- **[Vibepollo](https://github.com/Nonary/Vibepollo)** (Nonary & contributors) — Windows host evolution with on-demand virtual display, RTX HDR, and low-latency optimizations.
- **[Opus](https://opus-codec.org/)** (Xiph.Org Foundation), **[ENet](http://enet.bespin.org/)** (Lee Salzman), and **[OpenSSL](https://www.openssl.org/)**.

---

## 👤 Author & License

Developed by **Reinaldo Lopes** ([@Thiefxhunter](https://github.com/Thiefxhunter)).  
Distributed under the **BSD 3-Clause** license.
