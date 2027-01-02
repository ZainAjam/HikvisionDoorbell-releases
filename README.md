# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.5](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.5)

## What's New in v1.2.5
- **Reliable in-call relays**: When tapping Relay 1 or Relay 2 during an active call (or Live View talking), the app briefly pauses two-way audio, fires the relay through the broker, and automatically resumes audio (video and call timer stay uninterrupted).
- **Pairs with broker `v0.7.9`**: Displays **`Doorbell: Active call (polling paused)`** with the active device name instead of `unreachable` while two-way audio is open.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
