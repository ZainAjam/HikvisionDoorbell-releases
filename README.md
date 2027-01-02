# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v0.9.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v0.9.0)

## What's New in v0.9.0
- **Shared Call History with snapshots**: Renamed **Missed Calls** to **Call History** with **Answered**, **Rejected**, and **Missed** tabs synced from the **Hik Doorbell Broker** add-on (`v0.6.0`). Shows which device answered each call and a bell-press camera snapshot thumbnail (tap to enlarge).
- **Broker retention settings**: Configure `history_retention_days` (default 30) and `snapshot_retention_days` (default 7) in the Home Assistant add-on.
- **Bluetooth replaces Earpiece** in talk mode (`Mute / Speaker / Bluetooth`), staying visible and dimmed when disconnected (proximity-to-ear auto-earpiece still works).
- **Steady portrait Live View**: Camera feed stays locked at the talk-mode height when toggling talk on and off.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
