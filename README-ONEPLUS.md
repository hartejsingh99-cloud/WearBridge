# WearBridge for OnePlus Watch 2 (patched)

iPhone notifications on a OnePlus Watch 2 (Wear OS 5) over Bluetooth, using Apple's
built-in notification sharing (ANCS). No app needed on the iPhone.

Based on [k97/WearBridge](https://github.com/k97/WearBridge) (MIT). Working since 2026-10-13.

## What's here

| Path | What it is |
|---|---|
| `wearos-app/` | Watch app source, with the changes applied |

## Install / reinstall on the watch

1. On the watch: Settings → System → About → tap **Build number** 7×, then Developer options → **ADB debugging** on.
2. On the Mac, pause O+ Connect. Its root service grabs OnePlus devices over USB and steals the adb connection:
   ```bash
   sudo launchctl bootout system/com.oplus.dsp.core
   ```
3. Plug in the watch. Use a fresh adb port (O+ Connect's leftover adb can hold 5037), and tap **Allow** on the watch:
   ```bash
   export ANDROID_ADB_SERVER_PORT=5039
   adb devices
   adb install -r -g wearos-app/app/build/outputs/apk/debug/app-debug.apk
   ```
4. Restore O+ Connect afterwards:
   ```bash
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.oplus.dsp.core.plist
   ```

Installing over the top keeps the pairing. A build signed with a different key won't
install over it: uninstall first, then pair again.

## Pair the iPhone (first time, or after unpairing)

1. Watch: open **WearBridge** → **Pair New Device** → **Start Scanning**. The watch is visible for 2 minutes.
2. iPhone: **Settings → Bluetooth** → tap **`neP`** (the watch's Bluetooth name) → **Pair**.
3. If asked, allow the watch to receive notifications. In the iPhone's Bluetooth settings,
   **ⓘ next to neP → Share System Notifications** must be on.

After that, the iPhone reconnects by itself whenever the watch is in range, including after reboots.

## Changes vs upstream (why the stock build fails on this watch)

1. **Startup crash:** the watch has no `android.software.telecom`, so `registerPhoneAccount` threw.
   Telecom is now skipped when unsupported; calls use the app's full-screen call alert instead.
2. **UI crash:** wear-compose-foundation 1.4.1 reads `Settings.Global` reduce_motion, which
   throws at targetSdk 35. Fixed with `targetSdk = 34`.
3. **Pairing without the iPhone app:** the watch advertises as an ANCS accessory (service
   solicitation) so it appears in iPhone Settings → Bluetooth (`AncsAdvertiser.kt`, `MainViewModel.kt`).
   Upstream only finds iPhones running its companion app.
4. **Reconnect:** iPhones mostly ignore connections started by the watch (GATT 133), but they
   reconnect automatically to a paired accessory that advertises. The service now advertises
   in the background while disconnected, and re-advertises every 60 s because the watch's
   MCU co-processor restarts Bluetooth (`AncsService.kt`).
5. **Remember the iPhone by address:** an iPhone paired this way has no stored name, so the
   upstream "name contains iPhone" lookup failed after reboots (`BleConnectionManager.kt`).
6. Added the `BLUETOOTH_ADVERTISE` permission.
7. **No watch-initiated reconnect (fixed 2026-10-14):** upstream reconnects with `autoConnect`, which
   left the app on "Connecting to iPhone..." without advertising. That happened after an OTA reboot
   on Oct 14 and notifications stopped. The watch now advertises whenever it isn't connected, and the
   iPhone always does the reconnecting.
8. **Bluetooth restarts:** a Bluetooth crash or restart kills the GATT connection without any callback.
   The service now listens for Bluetooth off/on, resets, and advertises again.
9. **Call screen:** Android 14 blocks background apps from opening the full-screen call screen.
   The app now declares "display over other apps"; after installing, grant it with
   `adb shell appops set com.wearos.ancsbridge SYSTEM_ALERT_WINDOW allow`.

## Rebuild

```bash
cd wearos-app
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME=$HOME/Library/Android/sdk
echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew assembleDebug
# → app/build/outputs/apk/debug/app-debug.apk
```

## Known limits

- Calls: alert with Answer/Decline on the watch; the audio stays on the iPhone.
- Not yet verified: behaviour off the charger over long periods, when the MCU low-power mode is more active.
- If notifications stop: plug the watch in and check `adb logcat | grep -E "AncsService|AncsAdvertiser|BleConnectionManager"`.
  The WearBridge status line should read "Connected to iPhone".
- If adb lists nothing while the watch is plugged in, the watch's USB link has hung. Unplug and replug it.
