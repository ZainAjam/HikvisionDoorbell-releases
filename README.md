# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.0.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.0.0)

## What's New in v1.0.0
- **Keypad PIN Codes manager**: New **PIN Codes** button on the Home screen backed by **Hik Doorbell Broker `v0.7.0`**. Create **long-life**, **temporary**, or **one-time** PINs (`4–8` digits, random 6-digit generator, per-door access), reveal/hide, copy/share, edit, and delete PINs with automatic expiry cleanup.
- **Biometric App Lock**: Protects the app with fingerprint/face/device PIN (re-locks after 15 s in background) while **never blocking incoming doorbell rings**.
- **False low-volume toast fix**: Stopped the false `"Call volume is low"` warning on Samsung One UI when starting a call at max volume.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
