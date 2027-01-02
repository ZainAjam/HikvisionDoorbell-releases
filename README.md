# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.6](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.6)

## What's New in v1.2.6
- **Android Auto incoming call & `IOT` API level update**: Upgraded incoming ring notifications to `Notification.CallStyle.forIncomingCall(...)` on Android 12+ so head units can bridge incoming doorbell calls natively, and bumped `androidx.car.app.minCarApiLevel` to `6` for `category.IOT` compatibility.
- Includes all fixes from **v1.2.5** (reliable in-call relays with brief audio pause/resume, paired with broker `v0.7.10`).

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
