# Getting started

## Install

Download the standard `nightzuku-<tag>-release.apk` from [GitHub Releases](https://github.com/kerneldroid/Nightzuku/releases). Its package ID is `kerneldroid.nightzuku`. Use the same package variant and signing certificate for future updates. Android may ask you to allow APK installation from the app that opened the download.

Try the standard build first. Some compatible apps check for the official Shizuku package ID. In that case, the separate compatibility stub can make Nightzuku discoverable. The stub shares the official Shizuku package ID, so only one can be installed at a time. The stub requires Nightzuku itself.

## Googlebook (experimental)

Googlebook compatibility is experimental on `dev`. The debug build and automated tests passed. The project has no physical Googlebook available, so pairing, startup, and app access still need on-device verification.

Install Nightzuku in your main Android account. If your device offers **Wireless debugging**, use Android's pairing screen and follow the wireless startup steps below. ADB availability depends on the device and its management policy. [Googlebook compatibility details](https://github.com/kerneldroid/Nightzuku/blob/dev/docs/googlebook.md)

## Start the service

### Wireless debugging on Android 11 or later

1. Connect to a trusted Wi-Fi network and enable **Developer options**. On many devices, tap **Build number** seven times in **Settings → About phone**.
2. Enable **Wireless debugging** in Developer options.
3. In Nightzuku, open the wireless debugging pairing flow. In Android Settings, choose **Pair device with pairing code** and enter the active code in Nightzuku's pairing notification. Allow notifications if prompted.
4. Return to Nightzuku and tap **Start**. Confirm that the home screen shows the service running.

Pairing establishes trust with the device. You may need to start the service again after reboot even when pairing is remembered. Android 17 and later may ask for Local Network access for discovery. For a watch, see the [Wear OS pairing guide](https://github.com/kerneldroid/Nightzuku/blob/dev/docs/wearos-pairing.md).

### ADB from a computer

Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) on your computer. Enable **USB debugging**, connect and unlock the device, then accept the authorization prompt from your own computer. Run `adb devices` and check that the device appears as `device`. Copy the full ADB command displayed in Nightzuku's computer startup section and run it on the computer. The generated command uses the installed APK's current location and can change after an update.

### Root

On an already rooted device, tap **Start** in Nightzuku's root section and approve the request in your root manager. A client authorized through a root-started service can have broader access than it would through an ADB-started service.

## Start after reboot

Open **Settings → Startup** and enable **Start on boot**. Pick **Root** or **Wireless ADB** as supported by your device. Wireless auto-start depends on available Wi-Fi, wireless debugging, and device policy. If auto-start fails, open Nightzuku and start the service manually.
