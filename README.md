# Hik-Doorbell Releases

APK downloads for the **Hik-Doorbell** Android app (`Android 8+`, `arm64-v8a`).

**Latest release:** [v0.5.0](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases/tag/v0.5.0)

## What's New in v0.5.0
- Renamed to **Hik-Doorbell** with a new shieldless launcher icon featuring a larger doorbell unit (camera lens and illuminated bell button).
- Replaced "Send test push" with **Test connection** in Settings (tests both local and remote broker URLs and shows a Toast).
- Fixed silent Live View / in-call door audio (`CallAudioRouter`, transient AudioFocus, routing re-assertion, gentle incoming door boost, and low-volume hint).
- Added in-call audio output switcher (**Speaker / Earpiece / Bluetooth**) and ear proximity blackout (raising to ear switches to Earpiece; lowering restores the screen without changing the selected output).

## Install
1. Open the [Releases page](https://github.com/ZainAjam/HikvisionDoorbell-releases/releases) and download `DoorbellRinger.apk`.
2. Open the APK on your Android phone or tablet (or run `adb install -r DoorbellRinger.apk`).

## Updates
Future updates can be installed directly from **Settings -> App Updates -> Check for updates** inside the app.

This repository contains release binaries only and does not contain source code.