# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.3](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.3)

## What's New in v1.2.3
- **Clear audio-owner feedback**: When another phone already holds the doorbell's audio channel, test calls immediately show **`Sound in use by <device name>`** (and `TalkSession` falls back to **`Sound in use by another device`**) instead of timing out with `Sound failed: timeout`.
- **Simulated physical press on "Send test push to all"** (with broker `v0.7.5`): Answering a test ring on one phone now stops ringing on all other phones without touching the physical doorbell.
- **MPEG-TS software decoding**: Switched relayed `https-ts` decoding to software decode so mid-GOP joins (3+ phones watching) never lock hardware decoders into a blank frame.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
