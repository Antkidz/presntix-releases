<p align="center">
  <img src="assets/banner.png" alt="Presntix by AntKidz Labs" width="640">
</p>

<p align="center">
  <b>Playback app for LED screens at presentation-based events.</b><br>
  Scenes &amp; layers, Preview / Program, a clean HDMI output, Google Slides, music, SFX and an audio mixer in one app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.02-brightgreen" alt="Version 1.02">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-lightgrey" alt="macOS Apple Silicon">
  <img src="https://img.shields.io/badge/Windows-beta-orange" alt="Windows beta">
  <img src="https://img.shields.io/badge/language-English%20%7C%20Indonesia-blue" alt="English | Indonesia">
</p>

<p align="center">
  <a href="https://github.com/Antkidz/presntix-releases/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Presntix: scenes, multiview, program and preview, music deck, sampler and mixer" width="900">
</p>

> Test Presntix with your own screens and audio before an important event. The **Windows version is a Beta**, still at [1.01](https://github.com/Antkidz/presntix-releases/releases/tag/v1.0.1), with known problems in the browser.

---

## What is Presntix?

Presntix is made for the LED operator at events such as seminars, gala dinners, product launches and town halls. It works like OBS / vMix in Studio mode, without streaming:

- Build **scenes** from layers: video, images, logos, text, timers, camera / capture card, browser tabs, NDI sources.
- Prepare a scene in **Preview**, then **Cut** or **Fade** it to **Program**.
- Send a **clean output** to the LED screen over HDMI (full screen, no cursor), at any resolution, including **portrait** and LED strips.

## Features

**Visual**
- Scenes with layers: position, size, crop, rotation, opacity, video filters (chroma key, color, LUT…), blending modes
- Cut, Fade and other transitions with adjustable duration
- **Now & Next Slide**: the slide on air, the next slide and the slide number, for Google Slides and PDF
- **PDF** as a source, with Prev / Next page
- Monitors and browser tabs can open in their own window, on another screen for example
- **Built-in browser with tabs**: Google Slides (Google sign-in, videos in slides play with sound), Next / Prev slide buttons
- **Scene as a source**: use a scene inside another scene, with safe editing while it is on air
- **Shape / Rounded** filter: rounded corners, circle, oval, soft edge, border
- Camera / capture card with resolution, frame rate, its own audio and rescale to the canvas
- **Timer** source: count down from a duration or to a clock time, or count up; transparent or custom background, warning colors, overtime, beeps in the operator's headphones
- Live media bar under Program: elapsed / total / remaining time of the video on air, with Restart and Play / Pause
- **Lower third**: a global overlay above Program that stays up across scene changes. Type a name and title, 3 built-in designs with in / out animation, your own bar / accent / text colors, check it on Preview first, optional auto-hide, hotkey and MIDI. Included in the HDMI output, NDI and recordings
- **NDI** input and output (video + audio)

**Audio**
- Mixer: faders, pan, stereo / mono / left / right per channel, mute, meters, **PFL** to headphones, FX per channel (EQ, compressor, limiter, gate, delay, **ducking**)
- **Audio inputs** (mics, audio interface inputs, stereo or mono per input): they appear in the mixer while the device is connected and go to the recording and NDI, with or without the speakers
- **Program** and **Cue** outputs on different audio devices, plus extra outputs mirrored to more interfaces
- **Ducking (sidechain)**: the music dips automatically while the MC mic is speaking (threshold, amount, attack, hold, release). Only the speakers, recording and NDI are ducked; headphones (PFL) hear the music untouched
- Music deck with waveform, playlist, fade out; **sampler** with 16 pads for SFX; audio-follow-video
- **Scene music cue**: each scene can crossfade to a chosen song, fade the music out, or keep it playing when it goes to Program, with its own fade time

**Show**
- Save / open show files, plus "Save show + media" to one folder you can take to another computer
- **Record** Program + Master audio to MP4
- Keyboard hotkeys and **MIDI**
- Interface in **English or Indonesian** (Settings → General)
- Recovery after a crash, and a question before quitting while on air
- Update check

## System requirements

| | |
|---|---|
| **macOS** | Apple Silicon Mac (M1 / M2 / M3 / M4), macOS 12 or later |
| **Windows** | Windows 10 / 11, 64-bit: **Beta** (still being tested) |
| Recommended | A second screen / HDMI for the LED output, an audio interface for the sound system |

## Install (Mac)

1. Download **`Presntix-x.y.z-mac-arm64.dmg`** from [Releases](https://github.com/Antkidz/presntix-releases/releases/latest).
2. Open the `.dmg` and **drag Presntix to the Applications folder**.
3. Open Presntix from Applications / Launchpad.

**macOS says Presntix "cannot be opened" or "cannot be verified"?**
That is normal: Presntix is free and does not use a paid Apple certificate. Once per version:

1. Click **Done / OK** in that message.
2. Open **System Settings → Privacy & Security**.
3. Scroll down; under *Security* click **Open Anyway**, then confirm.

The first time you use a camera, capture card or NDI, macOS asks for **Camera / Microphone / Local Network** access: choose **Allow**.

## Install (Windows, Beta)

> **Beta** = still being tested: expect rough edges.

1. From the [1.01 Beta release](https://github.com/Antkidz/presntix-releases/releases/tag/v1.0.1) download either
   - **`Presntix-Setup-x.y.z-windows-beta.exe`**: installer, or
   - **`Presntix-Portable-x.y.z-windows-beta.exe`**: no install, just run it (handy on a USB stick).
2. Windows may say **"Windows protected your PC"**: click **More info → Run anyway** (the app is free and not signed with a paid certificate).
3. NDI works out of the box; no extra NDI software is needed.

## Updates

Presntix checks for a new version every time it opens. When there is one, an **"Update available"** card appears with a **Download** button. Install it the usual way (drag to Applications, replace the old one). Your shows, settings and sign-ins stay safe.

An update is never installed by itself in the middle of a show.

## Credits

All code is written by **Claude Code** (Anthropic). Concept and ideas by **AntKidz Labs**.

Inspired by the workflow of **OBS Studio** (scenes, sources, Studio Mode). Presntix does not contain any OBS code.

---

<details>
<summary><b>Bahasa Indonesia</b></summary>

**Presntix** adalah aplikasi playback untuk layar LED di event berbasis presentasi: scene dan layer, Preview / Program dengan transisi, output HDMI bersih, browser bawaan dengan tab untuk Google Slides, PDF, Now & Next Slide, timer, lower third (nama + jabatan) yang tetap tampil saat ganti scene, NDI input/output, deck musik dan playlist, sampler SFX, music cue per scene (crossfade / stop / lanjut), ducking otomatis musik saat MC bicara, mixer audio dengan PFL serta output Program / Cue terpisah, audio input (mic / audio interface) untuk rekaman multicam, dan rekam ke MP4. Tampilan bisa Bahasa Indonesia atau English (Settings → General).

**Cara pasang (Mac Apple Silicon):** download `.dmg` dari [Releases](https://github.com/Antkidz/presntix-releases/releases/latest), seret Presntix ke Applications. Kalau macOS bilang aplikasi tidak bisa diverifikasi, buka *System Settings → Privacy & Security* lalu klik **Open Anyway** (sekali per versi). **Windows (Beta, masih tahap uji coba, versi [1.01](https://github.com/Antkidz/presntix-releases/releases/tag/v1.0.1)):** download `Presntix-Setup-…-windows-beta.exe` (installer) atau `Presntix-Portable-…-windows-beta.exe` (langsung jalan tanpa instal). Kalau muncul "Windows protected your PC", klik **More info → Run anyway**.

**Kredit:** semua coding dilakukan oleh Claude Code, konsep dan ide dari AntKidz Labs. Terinspirasi dari sistem OBS Studio (scene, source, Studio Mode); Presntix tidak memakai kode OBS.

</details>

---

<p align="center">
  <img src="assets/icon.png" width="64" alt=""><br>
  <sub>© 2027 AntKidz Labs. Freeware, all rights reserved. This repository only hosts the installers; the source code is not public.<br>
  NDI® is a registered trademark of Vizrt NV. Built with Electron and Chromium.</sub>
</p>
