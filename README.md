# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.8](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.8)

## What's New in v1.2.8
- **Delete individual Call History items**: Each call row now has a delete button with confirmation dialog that removes the record and snapshot from both the broker (`v0.7.14`) and local device cache.
- **First Live View startup fix**: Warms up `LibVLC` immediately after pairing and adds a `7 s` first-frame watchdog retry so cold streams automatically reconnect without needing to back out and reopen.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
