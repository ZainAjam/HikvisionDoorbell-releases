# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v0.7.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v0.7.0)

## What's New in v0.7.0
- **Picture-in-Picture (PiP) video window**: Enabled by default (toggle in Settings). Switch apps during a call (e.g. to grab a delivery code) while keeping the live doorbell video floating in the corner with **Mute**, **Hang up**, **Relay 1**, and **Relay 2** icons.
- **Configurable Call duration timeout**: Set a max call length under **Settings -> Preferences** (default **2 minutes**, range 1-30).
- **Door audio & UI fixes**: Stopped Android Telecom's initial default state from pulling call audio off Speakerphone, and removed redundant `"Two-way audio OFF"` / `"Two-way audio stopped"` texts.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.