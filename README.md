# M2EA — Sega Model 2 Arcade Emulator for Android

A native, bare-metal **Sega Model 2 / 2A-CRX / 2B-CRX / 2C-CRX** arcade emulator engineered for Android. Free, no ads, zero frameskip.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Download_M2EA-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.rexsprolab.m2ea)
[![Official Website](https://img.shields.io/badge/Website-Full_Docs_%26_Game_List-111318?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.rexsprolab.com/projects/m2ea)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Igloo-Garage)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/igloogarage)

> **Latest Release:** `v0.6.3.6` · **Android 7.0+** (`arm64-v8a` & `armeabi-v7a`) · **70 Playable ROM Sets** across **4 Arcade Boards** · **57.5 Hz** Locked Frame Pacing

---

## 🆕 What's New in 0.6.3.6

- **Export / Import Backup:** New option in **ROM SOURCE** saves your save states, NVRAM, settings, and pad layouts to a single `.zip` and restores them cleanly after a reinstall.
- **Keep App Data on Uninstall:** Uninstalling M2EA now offers to retain your app data.
- **Gunblade NY (Score Attack):** Fixed the blue text at the top of the screen and the looping score sound.
- **High-Refresh Displays:** Smoother frame pacing on high-refresh-rate phones, eliminating periodic hitches.
- **Audio Stability:** Fixed brief music dropouts on fast phones.
---

## ✨ Highlights

- **Full Model 2 Board Family:** Supports original **Model 2**, **Model 2A-CRX** (SCSP), **Model 2B-CRX** (SHARC), and **Model 2C-CRX** (Fujitsu TGPx4 + DSB Z80 MPEG Layer II audio) — covering 70 ROM sets grouped into 26 clean game cards.
- **Native ARM64 JIT & 32-bit Hybrid Engine:** Custom ARM64 i960 runtime JIT with fastmem helpers, plus a computed-goto hybrid engine for 32-bit `armeabi-v7a` devices (holding full speed even on aging Snapdragon 801 hardware).
- **Dual-Core Zero-Frameskip Pipeline:** Emulation and OpenGL ES rendering run on separate performance cores for locked 57.5 Hz pacing.
- **Modern Video & CRT Presets:** True **Hor+ 16:9 widescreen** (widens 3D FOV without stretching HUD or light-gun aiming), three fast GLES 3.0 **CRT presets**, and single-pass **Qualcomm GSR 1.0** upscaling.
- **Controller-First UI & Light-Gun Support:** Full physical controller navigation across the entire launcher and settings, multi-version clone grouping (double-tap to fan versions, press-and-hold for native arcade `TEST` menu), and touch/offscreen-reload light-gun controls.
- **Bluetooth-Aware Audio:** Adaptive buffering for A2DP/BLE headsets alongside low-latency output for wired audio and speakers.

---

## 🚀 Quick Start

1. Download **M2EA** from [Google Play](https://play.google.com/store/apps/details?id=com.rexsprolab.m2ea).
2. Prepare your own **MAME split ROM sets** (`.zip`). Do not unzip or rename the archives.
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
- Partly derived from **MAME** (`BSD-3-Clause`); the ARM64 i960 JIT, renderer, and Android frontend are original work by [REXABYTE SOFTWARE INC.](https://www.rexsprolab.com/).
