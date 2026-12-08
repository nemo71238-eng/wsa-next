# WSA-TUF Android 15 customization

This fork starts from WSA-Next and keeps its Android 15 / WSA 2407 compatibility layer. The first customization changes the Android build identity to `WSA-TUF Android 15` and adds `ro.wsatuf.brand=WSA-TUF`.

## Play Store and app relaunch issue

The upstream Android 15 device configuration already contains:

```make
persist.sys.disable_cache_cleanup=true
```

Microsoft's WSA UserApp/SystemApp tried to kill all background app processes before every Windows launch. Android 15 rejects that operation without the required permission, and the result can look like Play Store or another app opens once and then does not reopen. The property disables that cleanup path so Android's normal process/lifecycle manager can keep apps warm and relaunch them.

If the problem still occurs in a built image, collect these before changing more code:

```powershell
adb connect 127.0.0.1:58526
adb shell getprop persist.sys.disable_cache_cleanup
adb shell dumpsys package com.android.vending
adb shell dumpsys activity activities | findstr /i "com.android.vending com.google.android.gms"
adb logcat -c
# Try opening Play Store, close it, then open it again.
adb logcat -d -v threadtime > play-store-relaunch.log
```

The fork must be built and tested on Windows 11 with the matching WSA 2407 host. A Linux sandbox cannot validate Hyper-V, WsaClient, Windows app intents, or the Play Store window lifecycle.

## Integrity note

A custom build is not an official WSA-Next release. Keep the upstream signature/integrity checks enabled, use separate WSA-TUF signing keys for release builds, and do not present modified images as upstream-signed WSA-Next images.
