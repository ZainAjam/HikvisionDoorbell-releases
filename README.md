# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.3.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.3.0)

## What's New in v1.3.0
- **`Reject all` in ringing notification**: Added **`Reject all`** directly to the incoming call notification alongside **Answer** and **Reject**.
- **Configurable ring duration (default `30 s`)**: Honors `ring_timeout_seconds` (`10–120 s`) from **Hik Doorbell Broker `v0.7.16`** **Runtime Settings**.
- **Missed & rejected call notifications**: Shows a tappable notification for missed calls or calls rejected by another device that opens **Call History** directly to the matching tab with that entry highlighted.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
