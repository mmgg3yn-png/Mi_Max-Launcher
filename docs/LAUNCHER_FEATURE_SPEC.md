# Mi_Max Launcher — expanded feature specification

This document extends the Me Island contract. It is an implementation target, not a claim that these features are already implemented.

## Product principle
Build one native Android launcher on the real Lawnchair/Launcher3 workspace. OEM-inspired features are independent, selectable modules and visual profiles; do not ship fake preview-only controls. Preserve upstream license notices. Do not copy proprietary system code, private assets, or trademarks as if this were an official OEM component.

## 1. Me Island
See ME_ISLAND_SPEC.md. Keep three genuinely different visual modes:
- HIS: HyperOS HyperIsland-inspired geometry, glass capsule, morphing contextual cards.
- LTIN: Dynamic-Island-inspired geometry and transitions.
- ColorOS: its own alert geometry, typography, and compact/expanded layouts.
The selected mode must alter layout and behavior, not just color. Idle state is hidden. Use only supported Android event sources and clearly disclose permission requirements.

## 2. Super Icons and icon system
- Resizable launcher icons and large/super-icon presentation inspired by Xiaomi HyperOS and OPPO ColorOS.
- Support per-icon size, label visibility, shape/mask, grid position, and supported icon-pack assets.
- Large icons may expose launcher shortcuts or widgets only where Android APIs support them; never pretend a static image is a functioning shortcut.
- Per-profile icon layouts and restore through backup.

## 3. Dock
- Configurable dock visibility, icon count, rows, icon size, labels, spacing, background, corner radius, transparency, and blur.
- Support one or multiple dock rows where the workspace implementation allows it.
- Presets and custom dimensions; preserve drag-and-drop and accessibility.

## 4. Flexible folders
- Configurable folder grid dimensions including 1x1, 2x1, 2x2, 3x3, 4x2, and other valid row/column combinations.
- Normal folders, large folders, and stacked-folder presentation.
- Folder preview layouts, open/close transitions, background and blur controls, per-folder sorting, and drag-and-drop.
- Validate dimensions against screen size and avoid clipping; adapt to portrait/landscape and display density.

## 5. OriginOS-inspired app transitions
- Configurable app launch/return transitions inspired by publicly observable OriginOS motion language: icon-to-window continuity, scale, fade, spring/easing, and background depth.
- Provide reduced-motion and low-memory modes.
- Use supported launcher transition APIs; do not promise control over every third-party app's internal animations or system-level task transitions.

## 6. Stacked widgets and stacked apps
- Real widget stacks using Android AppWidgetHost/AppWidgetManager, with user-authorized widget binding and lifecycle handling.
- Swipe or tap to switch stack cards; support reorder, resize, remove, and per-stack settings.
- Stacked-app groups are launcher collections/shortcuts, not multiple apps running inside one another. Switching launches the selected app normally.
- Keep widget provider identity, restore behavior, and permission failures explicit.

## 7. Blur, glass, and visual effects
- Configurable background blur/translucency for dock, folders, widgets containers, search and Me Island.
- Layered shadows, rounded surfaces, depth and motion inspired by HyperOS and ColorOS.
- Use Android-supported blur where available and a graceful translucent fallback on unsupported/low-end devices.
- Performance toggle and reduced-motion option; never make blur mandatory.

## 8. OEM-inspired feature profiles
Provide selectable feature packs, not claims of complete OEM firmware replication:
- Xiaomi HyperOS-inspired: Super Icons, large folders, widget/dock customization, glass effects and HyperIsland-inspired mode.
- iOS-inspired: widget stacks, App Library-style organization, folder presentation and smooth icon transitions.
- OPPO ColorOS-inspired: large icons/folders, flexible layouts, blur and live alert styling.
- OnePlus OxygenOS-inspired: home customization, gestures, clean layouts and animation controls.
- vivo OriginOS-inspired: app launch/return motion, interactive-looking home layouts implemented with real Android widgets/shortcuts.
- Samsung One UI-inspired: one-hand-friendly layouts, folder/widget customization and grid controls.
- Pixel-inspired: clean home, search, app suggestions where permitted, and minimal visual styling.
Each profile must state which features are implemented, approximate, permission-dependent, or unavailable to a third-party launcher. Profiles remain customizable and combinable.

## 9. Additional recommended features
- Live home-screen editor with preview and undo.
- Multiple home-screen profiles and quick profile switching.
- Full layout backup/restore, including folders, dock, widget placement metadata, icon settings and profiles (subject to Android widget restore limitations).
- Gesture Studio with configurable actions and conflict detection.
- Theme Studio, icon studio and wallpaper color adaptation.
- App hiding and optional launcher-level app lock, with clear limitations: launcher lock is not equivalent to Android secure app sandboxing.
- Smart search across installed apps, shortcuts and user-enabled sources.
- Focus mode, distraction controls and per-profile app visibility.
- Crash recovery, safe mode and last-known-good settings rollback.
- Accessibility, RTL/Arabic layout, screen-reader labels, large text and reduced motion.
- Performance monitor and low-memory preset suitable for Android Go.

## 10. Compatibility and honesty requirements
- Primary target: Android 14 Go / ARMv7 (armeabi-v7a); also build/test ARM64 where dependencies allow.
- No root or bootloader unlock for normal launcher features.
- Obtain overlay, notification access, widget binding, and other special access only through Android's user-facing permission flows.
- OEM-specific private APIs, system panels, lock-screen behavior, and privileged system animations cannot be guaranteed from a third-party launcher.
- Test on a low-memory ARMv7 device and emulator. Report each feature as implemented, built, device-tested, permission-dependent, approximate, or unavailable.
- Do not mark this specification as completed functionality. An APK and test evidence are required.