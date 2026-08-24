# Deatras WiFi Device Check

A small native Android app for **Deatras Network & Data Solution** that estimates how many client devices are active on the same Wi-Fi network as the phone.

## GitHub cloud build

This package includes a complete `.github/workflows/build-apk.yml` workflow. Follow `UPLOAD_TO_GITHUB.md` to publish the entire project with GitHub Desktop and download the resulting installable APK. Do not upload only this project's ZIP file to a repository.

## What the app does

- Confirms that the phone is connected to Wi‑Fi.
- Shows the phone IP address, router IP address, and local scan range.
- Scans the local IPv4 subnet without needing the router password.
- Shows an estimated client count, excluding the Wi‑Fi router but including the phone running the scan.
- Lists detected IP addresses and MAC addresses when Android exposes them.
- Recognizes common network, camera, server, web, and MikroTik service ports.
- Does not upload results, use analytics, or contact a cloud service.

## Important accuracy note

A generic phone app cannot read the router's official client table without the router's admin/API credentials. Sleeping phones, devices that block probes, AP/client isolation, guest Wi‑Fi, VLANs, and newer Android privacy restrictions can hide devices. This app therefore reports an **estimate of active devices**. The router or access controller remains the exact source of connected-client data.

## Open and build in Android Studio

1. Install the latest stable Android Studio and Android SDK 36.
2. Open this `DeatrasWifiDeviceCheck` folder as a project.
3. Allow Gradle to sync. The project uses Android Gradle Plugin 8.13.2, Gradle 8.13, Java 17, and only Android platform APIs. If Android Studio asks for a Gradle distribution, select version 8.13.
4. Connect an Android phone with USB debugging enabled, then click **Run**.
5. To make an APK, select **Build > Build APK(s)**. The debug APK will be created under `app/build/outputs/apk/debug/`.

For a distributable release, use **Build > Generate Signed App Bundle or APK**, create a private signing key, and keep that key backed up. Future versions must use the same key to install as updates.

## Test the non-Android core logic

From the project folder:

```sh
chmod +x tools/run_core_tests.sh
./tools/run_core_tests.sh
```

## Supported phones

- Minimum: Android 8.0 (API 26)
- Target: Android 16 (API 36)
- IPv4 Wi‑Fi networks are supported in version 1.0.

## Best next upgrade for Deatras

For exact results on managed customer routers, add a router-specific integration (for example MikroTik RouterOS API, TR-069/ACS, or the supported ONU/router management API). That version can show the official DHCP/association client list and friendly device names after authorized login.
