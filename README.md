# STAY IN CONTROL 3.0 — Daily Command Centre

**Product goal:** Every day, a user should know what needs to be done, what has been achieved, where they are falling behind, and what to improve next.

STAY IN CONTROL is an offline-first Android personal-management application built with Capacitor. It retains the existing Android application ID (`com.pradeep.stayincontrol`) and local-storage key (`sic_v2`) to support an in-place upgrade from earlier releases.

## Product areas

- **Home / Daily Command Centre:** editable daily message, daily intention, up to three priorities, progress across habits/tasks/priorities, achievements, overdue work, incomplete habits, upcoming commitments and a recommended next action.
- **Review:** seven-day consistency, individual tracker summaries, timed activity minutes and streaks.
- **Spaces:** user-created areas for daily checks, timed habits, tasks/lists, monthly budgets, expenses, bill reminders, journal and mood tracking.
- **Goals:** goals with target dates and measurable milestones.
- **Calendar:** dated appointments and commitments.
- **Money:** income, expense tracking, budgets and savings goals. This is a manual personal ledger; it does not connect to banks.
- **Insights:** a directional personal progress score. Only categories the user actually uses contribute to the score, so unused modules do not automatically penalise the user. It is not a clinical or scientific assessment.
- **Personal Coach:** deterministic on-device prompts based on the user's own recorded activity; it is not a cloud AI service.
- **Voice & accessibility:** device speech input where supported, read-aloud support, screen-reader labels, keyboard focus states, reduced-motion support and system font scaling.
- **Backup & restore:** local JSON export/import with size and structure validation and a replace-data confirmation.
- **Settings:** theme, local data controls, alert permission/status checks and test notifications.

## Android notifications

The Android build uses `@capacitor/local-notifications` 6.x. The GitHub Pages/PWA browser fallback uses `ServiceWorkerRegistration.showNotification()`; it does not call the unsupported `new Notification()` constructor.

- Android 13+ notification permission request.
- Android 12+ exact-alarm settings handoff when supported.
- Dedicated `sic_reminders_v3` channel with high importance and vibration.
- Bundled `sic_alert.wav` audio in `android-notification/res/raw` for channel sound.
- Daily check-in and per-tracker repeating reminders.
- One-time task, calendar and bill reminders.
- Stable app-owned notification IDs, pending-notification status inspection and a separate test notification.
- Android notification and exact-alarm permissions are inserted during the GitHub Actions build.

**Browser delivery caveat:** GitHub Pages browser reminders are checked by the open page timer, so the page must remain open for due-time detection. A service worker can display a notification once invoked, but it cannot independently run arbitrary local schedules while the browser is closed without a push service. Use the native Android APK for scheduled reminders when the app is closed.

**Android delivery caveat:** Android/OEM battery policies, user-disabled notification channels, Doze, exact-alarm permission and reboot behavior can affect delivery. Validate on the target phone. Do not use this app for emergency or safety-critical alerts.

## Build APK with GitHub Actions

1. Extract this ZIP.
2. Upload the contents of this folder to the root of the existing GitHub repository, replacing the previous project files.
3. Keep `capacitor.config.json` and the application ID unchanged.
4. Open **GitHub → Actions → Build Android APK → Run workflow**.
5. Download the `stay-in-control-3.0.1-android-apk` artifact.
6. Install `app-debug.apk`.

The workflow runs the application validation suite, installs Capacitor dependencies, generates the Android project, adds notification resources/permissions and the launcher widget, syncs plugins, and builds a debug APK.

### Upgrade and signing

The workflow produces a **debug APK**. Android only installs it as an in-place update if it is signed with the same debug key as the existing installation. If the key differs, Android may reject the update. Export an in-app backup before uninstalling anything. A public Play Store release requires a protected signing key, signed AAB, privacy policy, target-SDK review and Play Console testing.

## Data and privacy

- User-entered data is stored locally in the app's WebView storage.
- There is no account, cloud sync, analytics SDK, ad SDK or bank connection in this project.
- Export a backup before uninstalling, clearing app data or moving to another device.
- Voice recognition uses the device/browser speech service; Android may route recognition through a system service and may require connectivity depending on device configuration.

## Validation

Run locally:

```bash
npm run validate
```

The validation checks JavaScript syntax, Capacitor/PWA configuration, the bundled WAV resource, state migration, daily metrics, life-score bounds and home-screen rendering in a mocked runtime.

## Release status

Version 3.0.1 is a **notification compatibility hotfix and release candidate source package**, not a certified production release. Source-level validation is included and must pass in GitHub Actions. This environment did not complete dependency installation or an Android Gradle build, and no physical Android device was available for notification, widget, backup/restore, upgrade or accessibility testing. Complete `docs/QA-TEST-PLAN.md` before distributing it to other users.
