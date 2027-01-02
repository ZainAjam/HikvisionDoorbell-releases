# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.0)

## What's New in v1.2.0
- **PIN Codes fixes & defaults**: Sort and group preferences now save automatically (default: **Group: On**, **Sort: Person ID**). Create PIN popup order is now **Long-life PIN** → **Temporary PIN** → **One-time PIN**.
- **Fixed `"invalid content"` PIN error**: Broker `v0.7.2` now sends complete `UserInfo` payloads with DS-KV6124-compatible `RightPlan` format.
- **Landscape Live View video fix**: Fixed rotation reload and dynamic video surface resizing so landscape Live View displays the full-height centered camera feed cleanly.
- **Call History `All` tab & date grouping**: Added an **All** tab and grouped history items under descending date headers (**Today**, **Yesterday**, date).

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
