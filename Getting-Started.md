# Getting started

## Install

Download the standard `nightzuku-<tag>-release.apk` from [GitHub Releases](https://github.com/kerneldroid/Nightzuku/releases). Its package ID is `kerneldroid.nightzuku`. Use the same package variant and signing certificate for future updates. Android may ask you to allow APK installation from the app that opened the download.

Try the standard build first. Some compatible apps check for the official Shizuku package ID. In that case, the separate compatibility stub can make Nightzuku discoverable. The stub shares the official Shizuku package ID, so only one can be installed at a time. The stub requires Nightzuku itself.

## Googlebook and headless Android

Googlebook OS support is verified on `gbOS86` with Wireless debugging and KernelSU. On Headless System User Mode devices, Nightzuku selects the designated main user (or falls back to the lowest-ID full non-profile admin user when no main user is set) and keeps the paired TLS connection instead of switching to legacy TCP.

Install Nightzuku in your main Android account. If your device offers **Wireless debugging**, use Android's pairing screen and follow the wireless startup steps below. ADB availability depends on the device and its management policy. [Googlebook compatibility details](https://github.com/kerneldroid/Nightzuku/blob/main/docs/googlebook.md)

## Start the service

### Wireless debugging on Android 11 or later

1. Connect to a trusted Wi-Fi network and enable **Developer options**. On many devices, tap **Build number** seven times in **Settings → About phone**.
2. Enable **Wireless debugging** in Developer options.
3. In Nightzuku, open the wireless debugging pairing flow. In Android Settings, choose **Pair device with pairing code** and enter the active code in Nightzuku's pairing notification. Allow notifications if prompted.
4. Return to Nightzuku and tap **Start**. Confirm that the home screen shows the service running.

Pairing establishes trust with the device. You may need to start the service again after reboot even when pairing is remembered. Android 17 and later may ask for Local Network access for discovery. For a watch, see the [Wear OS pairing guide](https://github.com/kerneldroid/Nightzuku/blob/main/docs/wearos-pairing.md).

On phones, the Home overflow menu provides quick shortcuts to **Developer options**, **App info**, **Report issue**, and **About**.

### ADB from a computer

Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) on your computer. Enable **USB debugging**, connect and unlock the device, then accept the authorization prompt from your own computer. Run `adb devices` and check that the device appears as `device`. Copy the full ADB command displayed in Nightzuku's computer startup section and run it on the computer. The generated command uses the installed APK's current location and can change after an update.

### Root

On an already rooted device, tap **Start** in Nightzuku's root section and approve the request in your root manager. A client authorized through a root-started service can have broader access than it would through an ADB-started service.

## Offline restart and standby

When running in ADB mode (`UID 2000`), Nightzuku can restart or pause the server without Wi-Fi while its native supervisor (`libshizuku.so`) stays alive.

Open **Settings → Startup → Offline restart** on phones, or **Settings → ADB options → Offline restart** on Android TV and Wear OS, and choose a mode:

- **Restart only:** restart the running ADB service without Wi-Fi.
- **Standby (15 minutes / 1 hour / 6 hours / Until session ends):** stop the server while keeping shell access ready until you tap **Resume offline**, **End session**, or **Stop Nightzuku**.

Standby only lasts while the manager process lives; stopping the service ends both the server and the supervisor.

## Start after reboot

Open **Settings → Startup** and enable **Start on boot**. Pick **Root** or **Wireless ADB** as supported by your device. Wireless auto-start depends on available Wi-Fi, wireless debugging, and device policy. If auto-start fails, open Nightzuku and start the service manually.
