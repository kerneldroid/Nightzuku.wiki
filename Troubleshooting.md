# Troubleshooting

| Symptom | What to check |
| --- | --- |
| Pairing code expires or the notification is missing | Keep the pairing dialog open while submitting the code. Allow Nightzuku notifications, request a fresh code, and try again. |
| ADB says `unauthorized` | Unlock the device and approve the debugging prompt for your own computer. Reconnect the cable if the prompt does not appear. |
| Wireless pairing succeeds but Start fails | Keep Wireless debugging enabled and stay on Wi-Fi. On Android 17 or later, allow Local Network access if prompted. Use the computer startup method if the device blocks on-device wireless connections. |
| An app does not see Nightzuku | Confirm the service is running, review its permission in **Authorized Apps**, and check whether legacy compatibility is enabled. Some Shizuku clients also require the separate compatibility stub. |
| Service stops after restarting the device | Start it again. Review **Settings → Startup** if you enabled Start on boot. |
| Automation intent returns `HMAC_REQUIRED` or `RATE_LIMITED` | Open **Settings → Automation & Intents**, check **Require HMAC-SHA256** and the key's scopes/settings, and tap **Reload** to clear lockouts. |
| `rish` refuses to run from shared storage | Move `rish` and `rish_shizuku.dex` into your terminal app's private directory (for example `/data/data/<package>/files`) and run it there. |
| One UI crashes or drops `shizuku_server` startup | Update to `v13.7.1-r68` or later, which keeps the `app_process` command line compact to avoid One UI startup issues. |
| Offline restart unavailable | Confirm the service is running in ADB mode (`UID 2000`) and check **Debug Logs**. Offline restart is configured under **Settings → Startup** (phone) or **Settings → ADB options** (TV/Wear OS). |
| An update will not install | Check that the APK is for the same package variant and has the same signing certificate as your installed copy. |

For a public bug report, provide the Nightzuku build, Android version, device model, startup method, and steps to reproduce. Include relevant Debug Logs if available, after removing private information. Report vulnerabilities privately through GitHub Private Vulnerability Reporting as described in the [security policy](https://github.com/kerneldroid/Nightzuku/blob/main/SECURITY.md).
