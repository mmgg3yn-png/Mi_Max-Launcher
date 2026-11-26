# Mi_Max Launcher — project status

## Repository baseline
- Application name: Mi_Max Launcher
- Android package target: com.mimax.launcher (to be applied during branding/integration)
- Developer credit: محمد السعيد علي
- Assistant name: Mi_Max AI
- Intended source base: official Lawnchair Launcher, tracked as upstream/lawnchair.

## Compatibility target
- Primary device target: Android 14 Go, ARMv7 (armeabi-v7a).
- ARM64 support is also intended where upstream dependencies permit it.
- No root or bootloader unlock is required for normal launcher features.

## Implementation rules
- Preserve the real Launcher3/Lawnchair workspace, app drawer, widgets, drag-and-drop and launcher lifecycle; do not replace them with mock screens.
- Add Mi_Max features as native Android code and keep system-only capabilities clearly separated from ordinary launcher permissions.
- Never claim a feature is complete until its implementation and build/test evidence are present.
- Keep upstream license notices and document material modifications.

## Planned feature groups
- Pixel-style base experience with OEM-inspired selectable feature profiles for Xiaomi HyperOS, iOS, OPPO ColorOS, OnePlus OxygenOS, vivo OriginOS, Samsung One UI and Pixel.
- Me Island with independent HyperOS-inspired, Dynamic-Island-inspired and ColorOS-inspired layouts; event handling and explicit overlay permission.
- Super Icons, flexible dock, configurable folder grids (including 1x1, 2x1, 3x3 and 4x2), large/stacked folders, and real Android widget stacks.
- OriginOS-inspired app launch/return transitions, blur/glass effects with low-end fallbacks, gestures, live editor, themes, profiles, backup/restore, focus and privacy controls.
- Mi_Max AI with user-provided OpenRouter key, live model discovery, separate supported text/image/audio model selection, saved local conversations and error handling.
- Extension manager with per-extension permissions, compatibility/dependency checks, update support, crash isolation, last-known-good rollback, logs and maintenance/recovery UI.

## Scope and platform limits
- OEM feature packs are independent implementations inspired by publicly observable behavior, not complete copies of OEM firmware.
- Third-party launchers cannot access every privileged OEM/SystemUI feature or control every third-party app's internal/system transition.
- Special access must use Android's explicit user permission flows. Unsupported capabilities must be labeled honestly.

## Current status
- Repository documentation includes docs/ME_ISLAND_SPEC.md and docs/LAUNCHER_FEATURE_SPEC.md.
- These documents define the requested scope; they do not mean the features have been coded.
- No APK has been built yet. Feature completion and device compatibility must be reported only after corresponding code and CI/device tests exist.