# Awesome AirPods [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [繁體中文](README.zh-TW.md)

> A curated list of projects, tools, research, and resources for hacking, extending, and creatively using Apple AirPods / AirPods Pro / AirPods Max.

**Status:** First public curated list of its kind (as of 2026-10). Contributions welcome.

**Note:** There is currently **no public community custom firmware** you can flash onto AirPods. What exists today is protocol reverse-engineering, companion apps, firmware *image analysis*, and creative use of Apple's motion APIs.

---

## Contents

- [Start here](#start-here)
- [Protocol & reverse engineering](#protocol--reverse-engineering)
- [Companion apps](#companion-apps)
  - [Android](#android)
  - [Desktop (Windows / Linux / macOS)](#desktop-windows--linux--macos)
- [Motion, head tracking & creative hacks](#motion-head-tracking--creative-hacks)
- [Firmware analysis](#firmware-analysis)
- [Research & papers](#research--papers)
- [Closed-source / commercial (for reference)](#closed-source--commercial-for-reference)
- [Platform notes](#platform-notes)
- [Communities](#communities)
- [Related lists](#related-lists)
- [Contributing](#contributing)

---

## Start here

The projects people actually share. Everything below is the map around them, not a product catalog.

- **[LibrePods](https://github.com/librepods-org/librepods)** — The AAP implementation. ANC, in-ear detection, battery, gestures on Android / Linux.
- **[linux-client-for-airpods-pro](https://github.com/ozankenangungor/linux-client-for-airpods-pro)** — Read the AirPods Pro 3 heart-rate stream on Linux.
- **[whoisbadai](https://github.com/pavloshargan/whoisbadai)** — AirPod as a handheld IMU controller.
- **[HeadphoneMotion](https://github.com/kulich-ua/HeadphoneMotion)** — `CMHeadphoneMotionManager` demo.
- **[airtracker](https://github.com/crippler95/airtracker)** — AirPods as a low-latency head tracker (OpenTrack UDP).
- **[aap-head-tracker](https://github.com/FIocker/aap-head-tracker)** — AAP motion decoded for head tracking on Windows.

---

## Protocol & reverse engineering

Projects that document or implement Apple Accessory Protocol (AAP), Magic Pairing, and related Bluetooth stacks.

- **[LibrePods](https://github.com/librepods-org/librepods)** — Full AAP implementation unlocking ANC, in-ear detection, battery, gestures, Conversation Awareness, and more on Android / Linux. ([AAP Definitions](https://github.com/librepods-org/librepods/blob/main/docs/AAP%20Definitions.md))
- **[AAP-Protocol-Defintion](https://github.com/tyalie/AAP-Protocol-Defintion)** — Research notes on AAP / Magic Pairing packets and L2CAP PSM `0x1001`.
- **[apple-wireshark](https://github.com/pabloaul/apple-wireshark)** — Wireshark dissectors for various proprietary Apple Bluetooth protocols.
- **[librepods-rs](https://github.com/brianpht/librepods-rs)** — Minimal pure-Rust AAP implementation for Linux.
- **[airpods-helper](https://github.com/superninjv/airpods-helper)** — Linux Rust daemon: AAP over L2CAP, D-Bus, CLI, GTK4 widget.
- **[airpods-tui](https://github.com/annoyedmilk/airpods-tui)** — Linux Rust TUI + daemon over AACP: battery, noise modes, Conversation Awareness, stem settings, ear detection, Waybar JSON (GPL-3.0).
- **[MagicPodsCore](https://github.com/steam3d/MagicPodsCore)** — Open Linux backend (WebSocket API) for AirPods / Beats / Galaxy Buds / Pixel Buds: battery, noise control, and AirPods-exclusive settings (GPL-3.0).
- **[linux-client-for-airpods-pro](https://github.com/ozankenangungor/linux-client-for-airpods-pro)** — Reverse-engineered AirPods Pro 3 heart-rate stream on Linux: BlueZ daemon plus Rust / Python / C APIs and a desktop app.
- **[openulla](https://github.com/mstampfli/openulla)** — Reverse engineering of the AirPods Pro 2 (USB-C) H2 5 GHz lossless / low-latency link (firmware name ULLA): documents the AAP service-4 session setup, earbud state machine, and HCI / LMP steps, with a Linux probe that starts the session over PSM `0x1001`; the radio audio layer is not recovered yet (MIT).
- **[MousePods](https://github.com/starman-tech/mousepods)** — First public head-tracking path for AirPods 3 on Linux: documents Apple RemoteHID (HID over AACP, RTBuddy channel `0x800`) that AirPods 3 use instead of SensorDataWX, shows the motion sensors only appear at L2CAP MTU 2582 (up to ~210 Hz), and ships a no-root BlueZ / uinput head mouse that also supports AirPods Pro 2 (code Apache-2.0, findings CC BY 4.0).
- **[n7airpods](https://github.com/danfragoso/n7airpods)** — AirPods controls on a 2012 iPod nano 7th generation: a [NanoApps](https://github.com/nfzerox/NanoApps) app plus resident modules that speak AAP over the nano's own Bluetooth, with per-bud / case battery, noise control (incl. Adaptive) and Conversation Awareness in an iOS-style page; no iPhone needed; experimental, tested on one nano and one pair (MIT).

---

## Companion apps

Battery status, ANC controls, in-ear detection, and “pop-up” style UX outside the Apple ecosystem.

### Android

- **[LibrePods](https://github.com/librepods-org/librepods)** — See protocol section; the leading open companion.
- **[CAPod](https://github.com/d4rken-org/capod)** — Battery, in-ear detection, lid-open popup; supports many AirPods / Beats generations.
- **[OpenPods](https://github.com/adolfintel/OpenPods)** — Early open-source Android battery / status monitor.
- **[GreenPods](https://github.com/andrewkomkov/GreenPods)** — No-root Android companion (Kotlin / Compose): BLE battery, ear detection and auto-pause, plus AAP over L2CAP for noise control, Conversation Awareness, stem settings, and head tracking on recent Android, with a per-feature table of what the OS allows (MIT).
- **[OpenPodsMax](https://github.com/sidnvy/OpenPodsMax)** — Android companion for AirPods Max 2 (no root or Shizuku): listening modes, Personalized Volume, Conversation Awareness, battery, pause on removal / resume when worn, plus experimental ADB-registered controls inside Android’s Connected devices settings; early release (GPL-3.0).
- **[HyperPods-X](https://github.com/YeFeng233/HyperPods-X)** — Android app + LSPosed module for Xiaomi HyperOS (Kotlin / Miuix): native HyperOS lid-open popup and Super Island battery, listening modes and AirPods-reported settings (EQ, press duration, single-bud ANC and more) written with read-back confirmation, Conversation Awareness media ducking, and spatial audio that feeds the real AirPods head pose into the system head tracker; preview release tested on HyperOS 4 with AirPods 5 (GPL-3.0).
- **[OPods](https://github.com/arkylin/OPods)** — LSPosed module for OPPO / OnePlus ColorOS that works inside the official ColorOS processes and reuses the stock AirPods popup and settings page instead of a separate app: noise modes and Adaptive level, Conversation Awareness, press / EQ settings, ATT-based Transparency and hearing-aid tuning, head-pose input with experimental nod / shake detection, and the AACP / ATT payload shown under every control; verified on OnePlus 13 (ColorOS 17) with AirPods 5, Pro 3 features still untested (GPL-3.0).
- **[CodecInjector](https://github.com/wxxsfxyzm/CodecInjector)** — LSPosed module for Xiaomi HyperOS 4 (Android 17, arm64) that injects Apple AAC-ELD (and Samsung SSC for Galaxy Buds) into the system Bluetooth stack as software encoders, renders spatial audio through the phone's Dolby Spatializer, and drives head tracking from AirPods motion subscribed over the AACP channel HyperOS already holds; tested with AirPods Pro 3 (GPL-3.0).
- **[PodTide](https://github.com/Stormlyd/PodTide)** — Android companion based on CAPod with LibrePods protocol work (GPL-3.0): battery and lid-open popup, listening modes, auto-connect, and AirPods Pro 3 heart-rate readings with on-device history; FOSS build, no root; early ColorOS testing.
- **[Podlink](https://github.com/nikosszzz/podlink)** — Android companion talking to AirPods directly over Bluetooth L2CAP / AACP, with a Material 3 Expressive UI: live left / right / case battery with a Pixel-style notification and Android 17 Live Update chip, noise control (incl. Adaptive strength) from the app, Quick Settings tile and widgets, stem press actions, in-ear auto pause (GPL-3.0).
- **[Apods](https://github.com/miztaadam/apods)** — Clean-room, no-root Android companion for AirPods Pro 3 that speaks the iPhone's Bluetooth protocol directly: noise control modes, ear detection, per-bud and case battery, stem controls, 3-band EQ and headphone accommodation, hardened against aggressive background killing on ColorOS and One UI; Android 15+, APK releases (MIT).
- **[AirPords](https://github.com/yinvoke/airpords)** — No-root Android companion with its own AAP client over L2CAP (`0x1001`), in Chinese and English: battery and noise control in the notification shade, home screen widgets, connection popup, equalizer (opcode `0x63` decoded by the project), call gesture settings, find-by-sound, and firmware build decoding; full controls need Android 17, tested only on Xiaomi 14 (HyperOS 4) + AirPods 5 so far (GPL-3.0 with an attribution term).
- **[Podstem](https://github.com/Harshit-sehgal/Podstem)** — Beta fork of LibrePods (`android/rewrite`) in Kotlin / Compose that adds Live Listen, Voice Isolation for Live Listen and the voice recorder, background sounds with a sleep timer, AirPods Pro 3 heart-rate charts for up to a month, and a left-behind alert; Android 13+, with a README table of what each phone and Android version allows; no internet permission, tested only on Galaxy S23 (Android 17) + AirPods Pro 3 so far (GPL-3.0).

### Desktop (Windows / Linux / macOS)

- **[AirPodsDesktop](https://github.com/SpriteOvO/AirPodsDesktop)** — Enhanced desktop experience on Windows / Linux (WIP): battery, media, etc.
- **[PodBridge](https://github.com/bhemsen/PodBridge)** — Open Windows companion without drivers: battery, auto play/pause, optional ANC.
- **[NTPods](https://github.com/arctumn/ntpods)** — Windows port that grew out of LibrePods: battery, noise control, ear detection, Conversation Awareness, hi-res mic, Pro 3 heart rate; drivers open too (GPL-3.0).
- **[winpods](https://github.com/sinanovicanes/winpods)** — Lightweight Windows companion (Rust): battery, connection status, tray, low-battery alerts, movable widget (MIT).
- **[Earlo](https://github.com/kylianxdev/Earlo)** (formerly PodPilot) — Windows 10/11 tray companion (C#) for AirPods, Beats and Galaxy Buds: iPhone-style case-open popup, per-bud battery, ear-detection auto-pause, one-click connect, stem-swipe volume indicator; noise modes and Conversation Awareness via an experimental driver (MIT).
- **[NEXRON AirPods Battery Widget](https://github.com/nexron-studios/NEXRON-airpods-battery-windows)** — Windows 10/11 always-on-top battery widget (Tauri + Vue) that decrypts the encrypted BLE battery advert for exact left / right / case levels, using the `MagicAccIRK` / `MagicAccEncKey` keys read once from a Mac keychain on the same Apple ID; offline (GPL-3.0).
- **[WPods](https://github.com/FPNDev/wpods)** — Windows 11 companion (C#) with its own open drivers: stereo playback while the mic is on (mic exposed as "Headset (A2DP)"), local noise-suppression mic modes, noise control incl. Adaptive, Conversation Awareness, Personalized Volume, Hearing Aid, Pro 3 heart rate, press settings, nearby popup; needs Test Mode with Secure Boot off (GPL-3.0).
- **[linpods](https://github.com/DriftDeV/linpods)** — Linux port of WPods: battery, ear detection, noise control incl. Adaptive, and the stereo AirPods mic as a PipeWire source while music stays in A2DP stereo, with local noise-suppression mic modes; early 0.1, core features tested on AirPods Pro 2 (GPL-3.0).
- **[USB AirPods](https://github.com/ermanon/USB-AirPods)** — Hardware bridge: a Raspberry Pi Pico 2 W pairs with the AirPods over Bluetooth and shows up on Windows as a USB audio device, keeping 48 kHz stereo playback while the mic is on (mic via a separate AACP / AAC-ELD path), plus a Windows tray app for left / right / case battery and ANC; the PC Bluetooth adapter and AirPods firmware are untouched; experimental, tested on AirPods 4 ANC (GPL-3.0).
- **[AirPods Control for Windows](https://github.com/leosieltief-sudo/AirPodsControlTool)** — Windows 10/11 tray app (.NET, WPF): battery plus ANC / Transparency / Adaptive / Off and stem press-and-hold settings, reaching the AirPods through Windows' own WSL2 instead of an unsigned driver, so no Test Mode or Secure Boot change; early, tested on one PC with AirPods Pro 3 (MIT).
- **[PodPanel](https://github.com/fcs61/PodPanel)** — Windows tray panel: left / right / case battery and in-ear state, listening modes, lower audio latency (150 → 90 / 60 ms) for games, stereo playback while the mic is on, auto-pause when a bud comes out, synced volume bar (GPL-3.0).
- **[Near](https://github.com/jlbjulio/Near)** — Lightweight Windows companion (Rust): battery (left / right / case), case-open popup, auto-reconnect on earbud remove, ear-detection pause / resume, tray flyout (MIT).
- **[Hop](https://github.com/Ryannen/hop-audio)** — Windows 11 single-file app that hands AirPods between the PC and your iPhone / iPad automatically: touch the PC and they connect to it, pick up or unlock the iPhone / iPad and the PC lets go (never mid-call), by passively listening to the screen-on / in-use state those devices broadcast over Bluetooth; no driver, no app on the phone; ear-out also moves sound to the PC (GPL-3.0).
- **[AirPods Native for Windows](https://github.com/Gumko/airpods-native-win)** — Pure-Rust Windows 11 native companion (Win32 / Direct2D / WASAPI / WinRT): docked taskbar widget, Acrylic flyout, iOS-style case popup, bidirectional Apple H2 AAP (`0x1001`) controls via Microsoft-signed `usbip-win2` (Secure Boot on, no Test Mode), plus AAC-ELD HD mic and 100 Hz head tracking (MIT).
- **[PodPC](https://github.com/jallkay/PodPC)** (formerly AirPodsBar) — Windows 11 tray app (C#) that switches AirPods between an iPhone and a PC automatically, with a case-open battery popup and ear-detection pause; an optional proxy, partly ported from AirPods Native for Windows and using `usbip-win2` signed drivers (no Test Mode), adds noise control, 1 % battery and the iPhone's “Moved to Mac” banner; tested with AirPods Pro 3 + Intel AX210, calls through the proxy only lightly tested, unsigned installer flagged by some virus scanners (MIT).
- **[SyncPods](https://github.com/AristarhUcolov/SyncPods)** — One Go codebase for Windows, Linux and Android: case-open popup, per-bud / case battery with history, ear-detection pause / resume, noise control and AirPods settings, plus experimental Hearing Aid and custom Transparency on Linux; on Windows, noise control and settings need its own driver, which runs only in Test Mode until signed (GPL-3.0).
- **[AirpodsBattery-Monitor-For-Mac](https://github.com/mohamed-arradi/AirpodsBattery-Monitor-For-Mac)** — macOS menu-bar battery / widget.
- **[pods-control](https://github.com/raulgg/pods-control)** — macOS CLI (Homebrew) to read / set AirPods and Beats listening mode (off, transparency, adaptive, ANC) and Conversation Awareness via undocumented CoreAudio properties (MIT). ([Alfred workflow](https://github.com/laipz8200/alfred-airpods) built on it)
- **[btfo](https://github.com/damsleth/btfo)** — Single-file C CLI for macOS that parks AirPods (or any headset reporting Stereo HFP) in 48 kHz Stereo HFP through the private CoreAudio `'btfo'` switch, so an app can open the headset mic without music dropping to mono call quality; `status` shows the Stereo HFP flags, profile and sample rates (MIT).
- **[Spatial Audio Intel](https://github.com/LeonardoNXT/spatial-audio-intel)** — macOS install / status / uninstall scripts that set a feature-flag override to turn on native Spatial Audio and Dynamic Head Tracking on Intel Macs and Hackintosh systems (Apple lists Apple silicon only); verified on one i9-12900K Hackintosh with AirPods Pro 3 on macOS Tahoe 26.7.3, other hardware untested; reboot needed (MIT).
- **[Spatial Relay](https://github.com/shevlfs/spatial-relay)** — macOS 14.2+ menu-bar app (Apple silicon) that captures Spotify Desktop's stereo output with a Core Audio process tap and replays it through an Apple playback API that supports Spatialize Stereo, so the Fixed / Head Tracked Spatial Audio options work with it on AirPods; ad-hoc signed, not notarized (MIT).
- **[kAirPods](https://github.com/can1357/kAirPods)** — Native KDE Plasma 6 integration (Rust L2CAP backend + panel widget): battery, noise control, ear detection, auto play/pause (GPL-3.0).
- **[LinuxPods](https://github.com/Explor3Universe/LinuxPods)** — KDE Plasma 6 plasmoid + C++ daemon.
- **[airpods-plasmoid](https://github.com/MintOcha/airpods-plasmoid)** — Plasma 6 plasmoid: exact battery (incl. BLE when case opens nearby), listening modes (incl. Adaptive), stem / settings sync, ear detection, Conversation Awareness, and virtual spatial audio via `libmysofa` (MIT).
- **[EarPort](https://github.com/Anoryth/earport)** — GNOME Shell Quick Settings + C daemon over L2CAP: battery (incl. while on another device), noise modes, Conversation Awareness, ear detection, experimental Apple-device handoff (GPL-3.0).
- **[Cymba](https://github.com/mstroecker/Cymba)** — Native GNOME / libadwaita app (formerly LinuxPods (GNOME)): BLE battery (exact 1% once it pulls the advertisement key over AAP), noise control, multi-pair switcher, battery in GNOME Settings; early stage (GPL-3.0).
- **[GnomePods](https://github.com/michaelcaxias/gnomepods)** — GNOME Shell top-bar extension front end for [LinuxPods](https://github.com/Explor3Universe/LinuxPods) `linuxpods-daemon`: per-bud / case battery, noise modes, Conversation Awareness, One-Bud ANC; auto-restarts the daemon if D-Bus or AirPods data drops (GPL-3.0).
- **[omarchy-pods](https://github.com/thisisgm/omarchy-pods)** — AirPods panel for Omarchy: per-pod / case battery, listening modes, adaptive level, Conversation Awareness, One-Bud ANC, ear detection (MIT).
- **[autopods](https://github.com/voltcrash/autopods)** — AirPods plugin for the Noctalia desktop shell on Linux, with no LibrePods code: battery, listening modes, stem controls, stereo audio while another mic records, Pro 3 heart rate, and handoff with an iPhone (staying connected to both needs one BlueZ setting); tested with AirPods Pro 3 on Fedora Asahi (MIT).
- **[podctl](https://github.com/Rockykln/podctl)** — Linux CLI + daemon with a from-scratch AAP (L2CAP PSM `0x1001`) client: battery, listening modes, Conversation Awareness, ear-detection pause / resume, plus optional tray and case-open popup (Apache-2.0).
- **[MyPods](https://github.com/HanreichC/MyPods)** — Qt 6 / C++ Linux (and Windows) companion built on the MagicPods code base: Mac-style case-open popup, 1 % battery from decrypted BLE advertisements and AAP (handed to BlueZ / UPower), noise modes, Conversation Awareness, ear-detection pause, iPhone-to-PC auto handoff; tested on AirPods Max, Pro 3 support unverified, AI-assisted code (GPL-3.0).
- **[PodStudio](https://github.com/aleixbertranandreu/podstudio)** — Linux tray app (Rust + Tauri) for AirPods and Beats: per-bud / case battery, noise control, ear detection, equalizer, mic use without dropping to call quality (H2 models), head tracking with OpenTrack output, and a CLI with Waybar JSON; Windows beta without noise control. Developed and tested on AirPods Pro 3 only (MIT).
- **[airpods-transparency-linux](https://github.com/Taardisaa/airpods-transparency-linux)** — Linux (Python, Qt) control center, tray, and JSON CLI over AACP: battery, listening modes, and custom Transparency tuning (amplification, tone, ambient noise reduction, Conversation Boost, own-voice level) per ear with presets and automatic backups; validated on Ubuntu 22.04 + AirPods Pro 3, early stage (GPL-3.0).
- **[Aerotyne](https://github.com/azab0b/aerotyne)** — Linux AirPods app rewritten from LibrePods: one card per pair with manual or automatic connection, AAC by default, a charge guard that stops drained AirPods Max from reconnect loops, Pro 3 heart rate (window, terminal or taskbar, never logged), a game mode that asks for a smaller buffer (AirPods Max ~150 → ~60 ms), listening modes, battery and ear-detection pause (GPL-3.0).
- **[AirPods Linux Switch](https://github.com/IsaacLovisi/airpods-linux-switch)** (formerly Troca AirPods) — Automatic two-way AirPods handoff between an iPhone and a Linux PC: press play in any MPRIS player and the PC takes them, start audio on the iPhone and the PC pauses and lets go; a Python BlueZ / PipeWire daemon and a small iOS app talk over Tailscale, since Linux has no iCloud switching (MIT).
- **[airpods-tui](https://github.com/annoyedmilk/airpods-tui)** — Also listed under protocol; TUI + Waybar for Linux.
- **[airpods-helper](https://github.com/superninjv/airpods-helper)** — Also listed under protocol; includes GTK4 UI.
- **[MagicPodsCore](https://github.com/steam3d/MagicPodsCore)** — Also listed under protocol; Linux WebSocket backend.
- **[earbeat](https://github.com/amxv/earbeat)** — Live AirPods Pro 3 heart rate on the Mac: menu-bar reading with a 10-minute chart, plus an `earbeat live` CLI with text / JSON / CSV output; Apple silicon, macOS 14+, Linux CLI untested (Apache-2.0).
- **[Track Two](https://github.com/Bitaru/Track-Two)** — macOS menu-bar app for two listeners on one Mac: shares movie audio to two pairs of AirPods with independent volumes, and with two pairs of AirPods a Conversation mode lets you hear each other while the movie plays (MIT).
- **[AirPods Control for Logi Options+](https://github.com/TeoWeber/airpods-control-logi-options-plus)** — macOS Logi Options+ plugin that puts AirPods listening modes, mic mute and battery on the Logitech Actions Ring; tested with AirPods Pro 3 (MIT).

---

## Motion, head tracking & creative hacks

Using AirPods IMU / head-tracking data for sports, VR, and controllers — the Kinapod-style track.

- **[whoisbadai](https://github.com/pavloshargan/whoisbadai)** — Open experiment by Kinapod’s author: use a left AirPod as a “digital whip” IMU controller.
- **[HeadphoneMotion](https://github.com/kulich-ua/HeadphoneMotion)** — Demo of Apple’s `CMHeadphoneMotionManager` headphone motion data.
- **[AirPodsPro-Motion-Sampler](https://github.com/tukuyo/AirPodsPro-Motion-Sampler)** — Classic iOS sample: live motion readout, head-driven cube / table scroll, CSV export via `CMHeadphoneMotionManager` (MIT).
- **[airpods-native](https://github.com/kimmi0815/airpods-native)** — macOS 14+ Swift SDK and `pod-probe` CLI for raw six-axis IMU capture (up to 400 Hz accelerometer / 50 Hz gyroscope) over undocumented Bluetooth interfaces, with device-clock alignment, delivery-gap checks, CSV export, and offline synthetic test data; experimental, tested on AirPods Pro 3 (MIT).
- **[AirPosture](https://github.com/allenv0/AirPosture)** — iOS (open-sourced): turns AirPods head motion into a real-time posture coach (MIT).
- **[HeadsUp](https://github.com/Cagridgnn/HeadsUp)** — macOS menu-bar slouch warning from AirPods head tracking: calibrate your upright angle, get a notification when your head stays below it for 20 seconds, and see slouching minutes per hour / day; signed and notarized, English / Turkish UI (MIT).
- **[airpods-posture](https://github.com/anilsrml/airpods-posture)** — Linux: reads the AirPods head-tracking stream over AAP (BlueZ) and shows a slouch indicator in a KDE Plasma panel widget (GPL-3.0).
- **[airtracker](https://github.com/crippler95/airtracker)** — macOS: AirPods as low-latency head tracker, OpenTrack UDP out.
- **[aap-head-tracker](https://github.com/FIocker/aap-head-tracker)** — Windows: decode AAP motion (via MagicAAP) for head tracking.
- **[PodMotion](https://github.com/BourbonJin/PodMotion)** — Windows 11 x64: AirPods as a ~50 Hz (optional 100 Hz) 3-DoF head tracker while normal stereo playback stays on; decodes `SensorDataWX` over L2CAP PSM `0x1001` through a dedicated USB Bluetooth adapter bound to Microsoft-signed WinUSB (Secure Boot stays on, no test-signed drivers) and streams Euler angles / quaternions as binary or JSON UDP on localhost for OpenTrack, DAWs or your own code; verified on AirPods Pro 3 and AirPods 4 ANC with one MediaTek adapter, other adapters experimental (MIT).
- **[HeadPilot](https://github.com/sfevfs/HeadPilot)** — Windows x64 hands-free mouse (docs in Chinese): estimates gaze from a webcam, moves the cursor with AirPods head pose, or combines the two; the AirPods modes need a running [PodMotion](https://github.com/BourbonJin/PodMotion) backend (Apache-2.0).
- **[pods-head-tracker](https://github.com/batubozkan/pods-head-tracker)** — Raspberry Pi / any BlueZ Linux box opens the AirPods head-tracking stream and sends pitch / yaw to OpenTrack over Wi-Fi UDP or USB serial, optionally also acting as a USB sound card that forwards game audio to the AirPods (GPL-3.0).
- **[auricle](https://github.com/freaktopus/auricle)** — Linux: zero-dependency Rust client that opens the AirPods head-motion channel over L2CAP PSM `0x1001` and turns it into yaw / pitch angles (~23 Hz) as a JSON-lines stream, a local HTTP API with live dashboard, a `uinput` head mouse, or a head-steered browser bike game; tested on AirPods Pro 2 only, experimental (MIT).
- **[Headitude](https://github.com/DanielRudrich/Headitude)** — macOS: forwards AirPods orientation over OSC (MIT).
- **[Nod](https://github.com/ydisli/nod)** — macOS: hands-free pointer control with AirPods head tracking, aimed at accessibility / RSI.
- **[AirCursor](https://github.com/m-afham/AirCursor)** — macOS menu-bar app: AirPods head motion as a hands-free pointer with smart hover-click, stem click / double / triple (scroll), nod click and shake-to-pause; guided first-run tour (MIT).
- **[AirPointer](https://github.com/oscarcreatess/airpointer)** — macOS (Apple Silicon, AirPods Pro 3 / AirPods 4 ANC tested): use the closed AirPods case as an air-mouse pointer, tap the front to click; documents side effects before use (MIT).
- **[HeadControl](https://github.com/knockkeykey/HeadControl)** — macOS (Apple Silicon, AirPods Pro 2): bind six head gestures (tilt, turn, nod, shake) to global shortcuts or app switching, with per-gesture thresholds, calibration practice, and cross-talk testing (MIT).
- **[QuietGlass](https://github.com/clintonimaroo/quietglass)** — macOS: blur your screens when you look away, using AirPods head motion (or the camera).
- **[O-Pose](https://github.com/fengkaobanli/O-Pose)** — Android (OPPO ColorOS 16, root): read AirPods Pro 2 head tracking over AACP and drive system spatial audio.
- **[ZANKYO](https://github.com/shilokuma-inc/zankyo-apple)** — iOS / iPadOS / macOS / visionOS: one-handed BeatSaver rhythm game played with AirPods head motion.
- **[SkateFit Motion Lab](https://github.com/banddude/skatefit-airpods-motion)** — iOS experiment: records motion from a board-mounted AirPod plus the iPhone for skateboard trick / manual / landing detection, with a web tuning console (MIT).
- **[Silent Speech](https://github.com/Spiro-12/silent-speech)** — macOS + browser: AirPods motion sensors pick up jaw movement while you silently mouth one of seven trained sentences, and the Mac acts on it (text a contact, volume, music, calendar); per-user model, live replay demo, tested on one person so far (MIT).
- **[EDITH](https://github.com/prabindersinghh/edith-airpods)** — iOS 26 on-device AI voice assistant built around AirPods Pro: wake word or stem triple-press to talk, answers in your ear, and reads a nod or a shake from the AirPods motion sensors; anything that sends, deletes or changes something outside the phone (incl. typing a task into a laptop terminal for a CLI coding agent) waits for a nod; sideloaded build, needs an Apple Intelligence iPhone (Apache-2.0).
- **[FBT Pods](https://github.com/IROHAuwu/FBTPods)** — Windows: full-body tracking for SteamVR / VRChat by strapping AirPods to your legs; reads each bud's motion sensors over a dedicated Bluetooth adapter and solves hips, knees and feet as SteamVR trackers (one pair = one tracker); portable exe with guided pairing and calibration, UI in English / 繁中 / 日本語 / 한국어 / Español (Apache-2.0).
- **[Animate the Inanimate](https://github.com/arisaanto/animate-the-inanimate)** — iOS + macOS research prototype: anchors conversational voice characters to physical objects in a room using a belt-clipped iPhone (ARKit) for position and AirPods head-tracked spatial audio (`CMHeadphoneMotionManager`) so each character's voice comes from where the object stands; includes offline tests, Blender replay tools, and a web replay demo (MIT).
- **[LookAway](https://github.com/caramelpony/LookAway)** — macOS menu-bar app that uses AirPods motion sensors to cover or dim your displays when you turn your head away and lock the Mac when you walk off, optionally pausing Spotify / Apple Music (AGPL-3.0).
- **[SpatialPods](https://github.com/domainus/decky-spatial-pods)** — Decky Loader plugin for SteamOS (Steam Deck, Bazzite): PipeWire 7.1 binaural surround, with a head-tracked mode that rotates the virtual speakers from AirPods IMU quaternions read over L2CAP `0x1001` (standalone, OpenTrack UDP, or a MagicPodsCore patch) (GPL-3.0).
- **[OpenPocketCine](https://github.com/erik-sutton95/OpenPocketCine)** — Open-source iOS / Android field monitor for DJI Osmo Pocket cameras; the iPhone version can steer the gimbal with AirPods head tracking (Head Lock: calibrate a shared forward, then pan / tilt follow your head via Core Motion, stale samples rejected); experimental and iOS-only (Apache-2.0).

---

## Firmware analysis

Tools for inspecting Apple micro-device firmware images — **not** flashable custom firmwares.

- **[ftab-dump](https://github.com/19h/ftab-dump)** — Extract files from Apple micro-device `rkos` ftab firmware images.

---

## Research & papers

- **[MagicPairing](https://arxiv.org/abs/2005.07255)** ([ACM](https://dl.acm.org/doi/10.1145/3395351.3399343)) — SEEMOO / TU Darmstadt reverse-engineering of Apple peripheral pairing and security.
- **[InternalBlue — magicpairing examples](https://github.com/seemoo-lab/internalblue/tree/master/examples/magicpairing)** — Research PoCs / examples related to Magic Pairing.
- **[CVE-2026-43664](https://github.com/speedyfriend433/CVE-2026-43664)** — Write-up and Objective-C PoC: any sandboxed iOS / macOS app could read the paired AirPods Bluetooth MAC address (plus 150+ system preference keys) via `NSUserDefaults persistentDomainForName:` with no permission; credited in [Apple's iOS 27 security notes](https://support.apple.com/en-us/149034) (MIT).

---

## Closed-source / commercial (for reference)

Not open source — listed so readers can compare feature sets and product directions.

- **[Kinapod](https://kinapod.com/)** — iOS app that turns AirPods IMU into a sports sensor (disc, run, bowling, cycling, golf, jianzi, …). Uses `CMHeadphoneMotionManager`; no public repo found.
- **[MagicPods](https://magicpods.app/)** — Popular paid Windows companion (often compared in LibrePods / PodBridge READMEs); open Linux backend is [MagicPodsCore](https://github.com/steam3d/MagicPodsCore).

---

## Platform notes

- **No public custom flash firmware:** Protocol RE and image analysis exist; community flashable CFW for AirPods does not (as of this writing).
- **Android Bluetooth limits:** Full AAP features may need specific stacks, Vendor ID spoofing, or elevated privileges depending on OEM — check each project’s docs.
- **iOS motion APIs:** Kinapod-style apps typically need Automatic Ear Detection off and the mounted bud as mic to keep the motion stream alive.
- **Models:** Feature coverage varies by generation (AirPods 1–4, Pro 1–3, Max, Beats). Prefer projects that publish a support matrix.

---

## Communities

- LibrePods Discord / discussion links — see the [LibrePods](https://github.com/librepods-org/librepods) README.
- Hacker News, Reddit (`r/AirPods`, `r/linux`, Android communities) — search “LibrePods”, “AAP”, “Kinapod”.

---

## Related lists

- **[awesome-apple-ecosystem](https://github.com/Enzo-zsh/awesome-apple-ecosystem)** — Broader Apple cross-platform tools; mentions AirPodsDesktop, LibrePods, MagicPods under Other (not AirPods-focused).

---

## Contributing

PRs welcome. Please:

1. Add every entry to **both** `README.md` (English) and `README.zh-TW.md` (Traditional Chinese), in the same section and order.
2. Prefer **open-source** projects with a clear license; closed-source goes under the commercial section.
3. One link per project; include a one-line description of what it actually does.
4. Do **not** list malware, credential stealers, or anything that impersonates Apple services for fraud.

### Wishlist

- More head-tracking / VR bridges
- Documented AAP opcode tables beyond LibrePods
- Verified Beats / non-AirPods Apple earbuds coverage matrices

---

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain dedication for the list text. Linked projects keep their own licenses.
