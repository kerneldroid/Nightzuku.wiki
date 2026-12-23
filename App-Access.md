# Manage app access

1. Start Nightzuku and confirm the service is running.
2. Open the app that needs access and select its Shizuku or Nightzuku integration.
3. Review the requesting app in Nightzuku's permission prompt. Grant access only to apps you trust.

Use **Authorized Apps** (or **Apps** on Wear OS) on the home screen to review or revoke access. On phones, tap the left side of an app row to open its details or the right side to toggle access, and use the overflow menu to filter (**Granted only**), sort (**Granted first**), or grant/revoke all. Where offered, a session-only grant ends when the client process exits or the server restarts.

Open **Settings → Security & Access** (available on phone, Android TV, and Wear OS) to pause client access, restrict Binder delivery to authorized apps, configure user and profile access, or disable the legacy Shizuku wire. Disabling the legacy wire can prevent Shizuku-only clients from connecting. Access is scoped to the primary Android user by default.

On phone and Android TV, the terminal guide exports the files for `rish`, the interactive shell client. Copy `rish` and `rish_shizuku.dex` into your terminal app's private directory rather than shared storage (`rish` refuses to execute from `/sdcard` / shared storage). The shell runs with the privileges of the active server. The terminal guide is not included on Wear OS.
