# Me Island — implementation contract

Me Island is an independent Android overlay service, not a launcher-only widget. It is positioned around the display camera cutout and is hidden when there is no active supported event.

## Visual modes
- **HIS**: Xiaomi HyperOS HyperIsland-inspired mode. A compact glass-like capsule that morphs into contextual expanded cards. Match the interaction language and proportions as closely as practical without copying Xiaomi proprietary assets, trademarks, or private system code.
- **LTIN**: Dynamic-Island-inspired mode with its own compact/expanded states and activity transitions.
- **ColorOS**: a distinct live-alert visual system with its own geometry, transitions, and content layout.
- Switching modes must change layout geometry, typography, motion, and expanded content; changing only tint/color is not an implementation.

## Event sources
The first release must implement supported event adapters for:
- media playback (MediaSession / notification listener)
- charging and battery state
- countdown timer and stopwatch owned by Me_Max
- calls where Android exposes permitted call state
- downloads when the app owns or can observe the download
- recording status only for recordings started by this app or exposed through supported system APIs
- navigation and weather only through an explicitly connected/available app or provider
- notifications through user-enabled notification access

Unsupported private/system events must be shown as unavailable, not simulated.

## Gestures and multiple activities
- tap/long-press to expand or open details
- horizontal swipe to move between concurrently active cards
- upward swipe to minimize
- downward swipe to request a floating/expanded presentation where Android window policy permits
- multiple events coexist in a queue; switching cards must not stop the underlying activity

## Android permissions and lifecycle
- use a dedicated foreground service only while an active event needs persistent presentation
- request SYSTEM_ALERT_WINDOW only when the user enables overlay mode
- request NotificationListenerService access separately and explain why it is needed
- observe Android background execution and battery restrictions; expose a recovery/settings shortcut
- never collect notification contents or media metadata beyond what the user enabled

## Theme import
MT1 import requires a documented, versioned format, bounded file size, strict JSON/schema validation, and safe resource handling. Never execute imported scripts or code.

## Acceptance tests
- each theme has visibly distinct compact and expanded geometry
- no idle pill when there is no active event
- events can coexist and be switched without stopping playback/timer
- overlay can be enabled/disabled and survives app navigation within Android policy
- denied permissions result in a clear explanation, not a crash
- invalid/oversized MT1 input is rejected safely
- test on Android 14 Go / ARMv7 and a standard Android 14 emulator

## Fidelity note
This is a third-party implementation inspired by publicly observable HyperOS behavior. Exact one-to-one reproduction of Xiaomi's private SystemUI implementation or proprietary assets is not possible from a standalone launcher.
