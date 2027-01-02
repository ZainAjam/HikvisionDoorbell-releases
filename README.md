# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.4](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.4)

## What's New in v1.2.4
- **Sequential two-way audio auth**: Connects `GET audioData` before `PUT audioData` so the doorbell never receives two overlapping digest-auth handshakes (`Can't hear the door: the doorbell rejected the user name or password`).
- **Pairs with broker `v0.7.8`**: Adds `Cache-Control: no-store` on the broker Ingress page so drag-and-drop notification ordering and future UI updates appear immediately without a hard refresh.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
