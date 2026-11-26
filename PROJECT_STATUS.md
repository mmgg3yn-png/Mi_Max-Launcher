# Mi_Max Launcher — project status

## Repository baseline
- Application name: Mi_Max Launcher
- Android package target: `com.mimax.launcher` (to be applied during the branding/integration work)
- Developer credit: محمد السعيد علي
- Assistant name: Mi_Max AI
- Intended source base: official Lawnchair Launcher, tracked as `upstream/lawnchair`.

## Compatibility target
- Primary device target: Android 14 Go, ARMv7 (`armeabi-v7a`).
- ARM64 support is also intended where upstream dependencies permit it.
- No root or bootloader unlock is required for normal launcher features.

## Implementation rules
- Preserve the real Launcher3/Lawnchair workspace, app drawer, widgets, drag-and-drop and launcher lifecycle; do not replace them with mock screens.
- Add Mi_Max features as native Android code and keep system-only capabilities clearly separated from ordinary launcher permissions.
- Never claim a feature is complete until its implementation and build/test evidence are present.
- Keep upstream license notices and document material modifications.

## Planned feature groups
- Pixel-style home experience, multiple pages, app drawer search/categories, folders and icon/grid customization.
- Widgets through Android AppWidgetHost, backup/restore, gestures, profiles, focus mode and privacy controls.
- Me Island overlay with independently switchable LTIN / HyperOS-inspired / ColorOS-inspired layouts, event handling and explicit overlay permission.
- Mi_Max AI with user-provided OpenRouter key, live model discovery, separate supported text/image/audio model selection, saved local conversations and error handling.
- Extension manager with per-extension permissions, compatibility/dependency checks, update support, crash isolation, last-known-good rollback, logs and maintenance/recovery UI.

## Current status
This repository is initialized and the official upstream source is being pinned. No APK has been built yet. Feature completion and device compatibility must be reported only after the corresponding code and CI/device tests exist.
