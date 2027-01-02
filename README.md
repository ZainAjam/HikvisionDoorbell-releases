# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v1.2.9](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v1.2.9)

## What's New in v1.2.9
- **Added `Reject all` button**: On both portrait and landscape ringing screens, **Reject** now stops ringing on **this device only**, while **`Reject all`** stops ringing on **all paired devices** (and rejects the doorbell on real calls; skips the door on test rings with broker `v0.7.15`).
- **Pairs with broker `v0.7.15`**: Also adds a **`Rename`** button for paired devices in the broker Web UI.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.
