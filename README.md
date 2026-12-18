# M2EA — Sega Model 2 Arcade Emulator for Android

A native, bare-metal **Sega Model 2 / 2A-CRX / 2B-CRX / 2C-CRX** arcade emulator engineered for Android. Free, no ads, zero frameskip. Heavily optimized for low- and mid-range Android devices — the Samsung Galaxy S6 runs smoothly at 2× internal resolution.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Download_M2EA-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.rexsprolab.m2ea)
[![Official Website](https://img.shields.io/badge/Website-Full_Docs_%26_Game_List-111318?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.rexsprolab.com/projects/m2ea)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Igloo-Garage)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/igloogarage)

> **Latest Release:** `v0.7.0` · **Android 7.0+** (`arm64-v8a` & `armeabi-v7a`) · **70 Playable ROM Sets** across **4 Arcade Boards** · **57.5 Hz** Locked Frame Pacing

---

## 🆕 What's New in 0.7.0

- **LAN & Hotspot 2-Player:** Two phones on the same Wi-Fi network or mobile hotspot can play together with a live `JOIN LAN` session list and a `WI-FI` / `HOTSPOT` badge in the launcher (no internet, account, or server required).
- **Comm-Board Link:** *Daytona USA*, *Sega Rally Championship*, and *Cyber Troopers Virtual-On* link cabinet-to-cabinet just like the arcade hardware. M2EA automatically assigns Master/Slave roles and injects the Link ID into NVRAM—no network config files to edit.
- **Shared-Screen 2P Lockstep:** A second player can join on one display with per-game input masks, plus full 2-player light-gun support (independent trigger, aim, and offscreen reload) for *The House of the Dead*, *Virtua Cop*, and *Virtua Cop 2*.
- **Light-Gun CRT Flash Filter:** Suppresses the full-screen white calibration flash drawn by light-gun boards during 3D play on both GLES3 and Vulkan renderers.
- **Zero Gunner Buttons:** Corrected to the arcade's two-button layout (`A` = SHOT, `B` = BOMB), removing the unused third button.
- **Virtual Pad Modes:** The on-screen pad can now be set to **All**, **Partial**, or **OFF**.
- **Last Bronx Flicker Fix:** Fixed the 3-frame opponent clothing and victory close-up flicker caused by an undocumented `0x1a` geometry display list command (from 0.6.6).

---

## ✨ Highlights

- **Full Model 2 Board Family:** Supports original **Model 2**, **Model 2A-CRX** (SCSP), **Model 2B-CRX** (SHARC), and **Model 2C-CRX** (Fujitsu TGPx4 + DSB Z80 MPEG Layer II audio) — covering 70 ROM sets grouped into 26 clean game cards.
- **2-Player LAN & Hotspot Multiplayer:** Supports both **Comm-Board multi-cabinet** linking and **shared-screen lockstep** co-op/versus (including 2P light-gun titles) over local Wi-Fi or hotspot, with XOR forward-error-correction for lossy Wi-Fi.
- **Native ARM64 JIT & 32-bit Hybrid Engine:** Custom ARM64 i960 runtime JIT with fastmem helpers, plus a computed-goto hybrid engine for 32-bit `armeabi-v7a` devices (holding full speed even on aging Snapdragon 801 hardware).
- **Dual-Core Zero-Frameskip Pipeline:** Emulation and OpenGL ES rendering run on separate performance cores for locked 57.5 Hz pacing.
- **Modern Video & CRT Presets:** True **Hor+ 16:9 widescreen** (widens 3D FOV without stretching HUD or light-gun aiming), three fast GLES 3.0 **CRT presets**, and single-pass **Qualcomm GSR 1.0** upscaling.
- **Controller-First UI & Light-Gun Support:** Full physical controller navigation across the entire launcher and settings, multi-version clone grouping (double-tap to fan versions, press-and-hold for native arcade `TEST` menu), virtual pad modes (**All** / **Partial** / **OFF**), and touch/offscreen-reload light-gun controls.
- **Bluetooth-Aware Audio:** Adaptive buffering for A2DP/BLE headsets alongside low-latency output for wired audio and speakers.

---

## 📸 Screenshots

### 16:9 Widescreen vs 4:3

<p align="center">
  <img src="screenshots/16-9%20vs%204-3.webp" alt="M2EA 16:9 Hor+ widescreen compared with 4:3" width="420">
</p>

<p align="center"><sub>True Hor+ 16:9 widescreen (top) vs native 4:3 (bottom) — the 3D field of view widens without stretching the HUD or light-gun aiming.</sub></p>

### 🏎️ Racing

| Daytona USA | Manx TT Superbike |
|:---:|:---:|
| ![Daytona USA](screenshots/Daytona%20USA.webp) | ![Manx TT Superbike](screenshots/Manx%20TT%20Superbike.webp) |

| Super GT 24 | |
|:---:|:---:|
| ![Super GT 24](screenshots/Super%20GT%2024.webp) | |

### 🥋 Fighting

| Virtua Fighter 2 | Fighting Vipers |
|:---:|:---:|
| ![Virtua Fighter 2](screenshots/Virtua%20Fighter%202.webp) | ![Fighting Vipers](screenshots/Fighting%20Vipers.webp) |

| Last Bronx | Sonic the Fighters |
|:---:|:---:|
| ![Last Bronx](screenshots/Last%20Bronx.webp) | ![Sonic the Fighters](screenshots/Sonic%20the%20Fighters.webp) |

### 🎯 Action & Light-Gun

| The House of the Dead | Dynamite Cop |
|:---:|:---:|
| ![The House of the Dead](screenshots/The%20House%20of%20the%20Dead.webp) | ![Dynamite Cop](screenshots/Dynamite%20Cop.webp) |

| Air Walkers | Rail Chase 2 |
|:---:|:---:|
| ![Air Walkers](screenshots/Air%20Walkers.webp) | ![Rail Chase 2](screenshots/Rail%20Chase%202.webp) |

---

## 🚀 Quick Start

1. Download **M2EA** from [Google Play](https://play.google.com/store/apps/details?id=com.rexsprolab.m2ea).
2. Prepare your own **non-merged MAME ROM sets** (`.zip`). Do not unzip or rename the archives.
3. Copy them to your device and use **FIND → ADD FOLDER** or **IMPORT ZIP FILES** inside the app.
4. *(Optional)* Import custom artwork via **FIND → IMPORT GAME COVERS (.zip)**.

📖 **Full Supported Games List (70 ROM Sets), Controls Guide & Changelogs:**  
👉 [https://www.rexsprolab.com/projects/m2ea](https://www.rexsprolab.com/projects/m2ea)

---

## 💬 About This Repository

This repository serves as the official **documentation hub, compatibility reference, and issue tracker** for M2EA.  
Found a bug or want to report device performance? Please open an [Issue](../../issues) with your device model, Android version, and ROM set name.

---

## ⚖️ Legal & Attribution

- M2EA ships **no games, BIOS files, or Sega artwork** and provides no ROM downloads. Use only ROMs you legally own.
- Partly derived from **MAME** (`BSD-3-Clause`). M2EA only references MAME's BSD-3-Clause-licensed hardware parameters (such as memory maps, ROM definitions, and board/register specifications) rather than copying MAME's Model 2 emulation code; the emulation core, ARM64 i960 JIT, renderer, and Android frontend are original work by [REXABYTE SOFTWARE INC.](https://www.rexsprolab.com/).
