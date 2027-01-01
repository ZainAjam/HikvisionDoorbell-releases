# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v0.6.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v0.6.0)

## What's New in v0.6.0
- **Android Auto & Telecom calling**: Native incoming call popup on Android Auto with hands-free car Bluetooth audio and keypad **`1#` / `2#`** relay triggers, plus a dedicated **Hik-Doorbell** car app (**Live View** audio + Relays 1/2 and **Missed Calls**). Enable **Unknown sources** in Android Auto Developer settings for sideloaded installs.
- **`deviceBusy` reliability fixes**: Automatic retry when the doorbell briefly reports `deviceBusy`, plus a guard preventing audio from opening when `answer` fails.
- **Refined launcher icon**: Symmetric rose-pink-to-crimson gradient with a smaller centered doorbell.
- **Cleaner live call notification**: Single app icon (no overlapping badge) and **Hang up** action only.

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.