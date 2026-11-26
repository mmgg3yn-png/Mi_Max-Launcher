# Mi_Max Launcher

A native Android launcher project by **محمد السعيد علي**.

The project is intended to extend the real Lawnchair / Launcher3 codebase rather than imitate a launcher with static mock screens. The Android application package target is `com.mimax.launcher`; the in-app assistant is named **Mi_Max AI**.

## Device targets
- Primary: Android 14 Go, ARMv7 (`armeabi-v7a`).
- Secondary: ARM64 where upstream and dependencies support it.
- Normal launcher functionality must not require root or bootloader unlocking.

## Main feature scope
- Pixel-style home screen, app drawer, search, folders, widgets, icon/grid customization and gestures.
- Backup and restore, profiles, focus mode, privacy controls and theme customization.
- Me Island overlay with genuinely distinct layouts and behavior; overlay permission is required for display above other apps.
- Mi_Max AI using a key supplied by the user, live OpenRouter model discovery and locally stored conversations.
- A native extension manager with permission boundaries, compatibility checks, logs, crash isolation and rollback.

## Source and licensing
The official Lawnchair source is the intended upstream under `upstream/lawnchair`; the submodule configuration file is prepared, but the source gitlink has not yet been committed. Lawnchair's current `16-dev` branch is based on Android 16 Launcher3. The exact base branch will be selected only after checking Android 14 compatibility and build requirements. Preserve upstream license notices and record substantial changes. See [Lawnchair's license guidance](https://github.com/LawnchairLauncher/docs/blob/main/community/meta/license.md).

## Honest build status
The repository has been initialized and the project scope documented. **There is no Mi_Max Launcher APK yet**, and no feature should be considered complete until native implementation, successful CI build and relevant device tests are verified.
