# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v0.8.3](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v0.8.3)

## What's New in v0.8.3
- **PiP video recovery fix**: Switched LibVLC video rendering to `TextureView` and refreshed video layout on PiP exit so closing Picture-in-Picture and returning to the call no longer breaks the video feed.
- **Sound meter startup fix**: Fixed a race where live sound meters could freeze before two-way audio finished connecting.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
