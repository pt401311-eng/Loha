## 3.0.1 — Browser notification compatibility hotfix

- Replaced the unsupported `new Notification()` browser fallback with `ServiceWorkerRegistration.showNotification()`.
- Added service-worker registration recovery, permission checks, notification click-to-open behavior and browser notification diagnostics.
- Clarified that GitHub Pages browser reminders require the page to remain active for due-time detection; Android APK uses native scheduled notifications.

# Changelog

## 3.0.0 — Daily Command Centre release candidate

### Daily experience
- Re-centered the home page around daily intention, three priorities, measurable progress, completed actions, items needing attention and one recommended next action.
- Included daily priorities in the progress denominator so the headline reflects the actions the user actually planned for today.
- Corrected the task progress denominator to use tasks due/completed today rather than the entire task backlog.
- Preserved the existing home dashboard layout and the second-page seven-day review.

### Data quality and resilience
- Preserved the existing `sic_v2` local-storage key and Android application ID.
- Added v3 state normalization for daily plans, goals, milestones, events, income and savings targets.
- Limited migrated daily priority lists to three items without dropping the other app data.
- Added a 5 MB limit, structure validation and explicit replacement confirmation for backup imports.
- Rejected zero/negative expense and budget entries.
- Clamped savings progress display to 100% while retaining any over-target amount in the saved record.
- Made the life score use only dimensions the user has actually started using, with normalized weights.

### Android alerts
- Added a dedicated v3 notification channel and a bundled short WAV alert sound; the earlier `sound: 'default'` value did not identify a packaged Android raw resource.
- Corrected the Capacitor 6 exact-alarm response property to `exact_alarm`.
- Added notification permission/status inspection and kept test alerts separate from app-owned scheduled reminders.
- Added reminder scheduling for daily check-ins, tracker reminders, tasks, calendar events and bill reminders.
- Added a custom notification status icon and included sound/icon resources in the Android build workflow.

### Engineering and delivery
- Added a Node-based validation suite for source syntax, app configuration, notification assets, state migration, daily metrics, score bounds and home rendering.
- Reworked the service worker with versioned cache cleanup, same-origin GET handling and offline navigation fallback.
- Expanded GitHub Actions validation and Android build diagnostics.
- Updated project documentation, release caveats and physical-device QA plan.

## 2.5.0 — Reliability refinement
- Preserved application identity and local-storage continuity.
- Added defensive state normalization and reminder ID management.
- Added notification scheduling error reporting.
