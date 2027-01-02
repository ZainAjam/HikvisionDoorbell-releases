# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.7](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.7)

## What's New in v1.2.7
- **Removed unused Android Auto & Telecom components**: Cleaned out `auto/` (`androidx.car.app`), `telecom/` (`MANAGE_OWN_CALLS`), and `automotive_app_desc.xml` after dropping Android Auto compatibility. All core features (including `CallStyle` incoming & ongoing notifications, video, two-way audio, relays, Call History, PIN Codes, and PiP) remain intact.
- **Pairs with broker `v0.7.11`**: Adds multi-select checkboxes, **`Send test push to selected (N)`**, and a wider single-row **Order** column in **Paired Devices**.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
