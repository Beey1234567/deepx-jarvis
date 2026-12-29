# DeepX Jarvis `v4.7.0` (`versionCode = 71`)

## Assets
- **`DeepX-Jarvis-v4.7.0.apk`** (`10.64 MB`, `11,154,255` bytes)
  - Package: `ai.skydive.agent`
  - Min / Target SDK: Android 8.0 (`26`) / Android 16 (`36`)
  - ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86` (16 KB page-size aligned)
  - SHA-256: `b8b50d197dd51a8c95c1d27e7feaed75eef20b455674e13e43c99b2873437df1`
  - Signing: Same certificate as `v4.6.3` — existing `v4.6.3` users can update directly in-place without uninstalling.
- **`DeepX-Jarvis-Thumbnail.png`** (`1200×1200`)

## What's New in `v4.7.0`
- **Fixed Screen Control (Accessibility) enabling bugs on Android 12–16:**
  - Fixed `SkydiveAccessibilityService` in `app/src/sideload/AndroidManifest.xml` from `android:exported="false"` to **`android:exported="true"`** + `android:enabled="true"` (protected by system-only `android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"`), matching Android 12–16 requirements so all OEM ROMs (Samsung, Xiaomi/HyperOS, Oppo/Realme, OnePlus, Vivo, Pixel) reliably bind to Screen Control.
  - **Auto-hides Floating Overlay during Settings:** `PermissionChecker.openAccessibilitySettings()` and `openAppInfoSettings()` now stop `OverlayService` before opening Android Settings so no floating overlay window can trigger Android's tapjacking protection or block tapping the Accessibility switch.
  - **Direct deep-link to Deepx Screen Control:** Passes `:settings:fragment_args_key` (with safe fallback) to highlight `Deepx Screen Control` in Accessibility Settings.
  - **Smart Restricted Settings auto-helper:** If a user on Android 13–16 taps Screen Control and returns with it still OFF, DeepX automatically pops the step-by-step unlock guide (including Android 15/16 `Permissions` `⋮` location, `Force Stop` tip, and `APKMirror Installer / SAI` fallback when an OEM hides `⋮`).
- **Ultra-Simple 4-Permission Setup (Removed ALL High-Risk Clutter):**
  - **Removed** `CALL_PHONE`, `SEND_SMS`, `READ_CONTACTS`, `MANAGE_EXTERNAL_STORAGE`, `READ_MEDIA_*`, `READ/WRITE_EXTERNAL_STORAGE`, `WRITE_SETTINGS`, `ACCESS_NOTIFICATION_POLICY` (DND), `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, and `SkydiveNotificationService` (`BIND_NOTIFICATION_LISTENER_SERVICE`) from the sideload manifest and UI.
  - **Only 4 simple permissions remain:**
    1. **Screen Control (Accessibility)**
    2. **Floating Overlay** (`SYSTEM_ALERT_WINDOW`)
    3. **Microphone** (`RECORD_AUDIO`)
    4. **Notifications** (`POST_NOTIFICATIONS`)
  - Calling and SMS continue to work safely via Android's built-in Dialer (`ACTION_DIAL`), Messages (`smsto:`), saved contacts, and zero-permission System Photo/Contact Pickers.
- **Built-In Update Checker (`AppUpdateChecker.kt`):**
  - Automatically checks `Dipeshkrydv/deepx-jarvis-releases` (using existing `INTERNET` permission only — zero `REQUEST_INSTALL_PACKAGES`) and shows a clean 1-tap **Update Available** banner on Home & in **Settings → Permissions** so every user receives future updates immediately.

## Verification
- `testSideloadDebugUnitTest`: **58 suites, 325 tests, 0 failures, 0 errors, 0 skipped**
- `testSideloadReleaseUnitTest`: **58 suites, 325 tests, 0 failures, 0 errors, 0 skipped**
- `testPlayStoreDebugUnitTest`: **58 suites, 325 tests, 0 failures, 0 errors, 0 skipped**
- `lintVitalSideloadRelease` + `minifySideloadReleaseWithR8` + `assembleSideloadRelease`: **BUILD SUCCESSFUL**
- `zipalign -c -P 16 -v 4`: **Verification successful**
- `aapt2 dump permissions` & `xmltree`: Verified zero removed permissions, `SkydiveAccessibilityService` has `enabled=true` & `exported=true` with `BIND_ACCESSIBILITY_SERVICE`.
