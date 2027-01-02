# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.2](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.2)

## What's New in v1.2.2
- **Fixed `Invalid or revoked device token.` when answering calls**: Fixed `BrokerClient.answerCall()` so it properly sends `Authorization: Bearer <token>` and `Content-Type: application/json; charset=utf-8`.
- **Always broker video fan-out**: Paired phones now always stream video through the broker's `go2rtc` relay so the doorbell only serves **1 RTSP stream**, avoiding the DS-KV6124's 2-stream limit when 3+ phones ring or view at once.
- Includes all features from **v1.2.1** (full broker test rings with token check & two-way audio) and **v1.2.0**.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
