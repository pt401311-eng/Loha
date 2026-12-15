# STAY IN CONTROL 3.0 — QA test plan

Use a real Android handset. Record device model, Android version, app build number and test date. Do not mark a test passed solely because the APK installs.

## A. Install and upgrade
- [ ] Fresh install opens without a crash.
- [ ] Existing v2.5 installation upgrades in place with the same signing key.
- [ ] Existing habits, dates, timed minutes, tasks, expenses, budgets, journal entries and goals remain intact.
- [ ] If signing keys differ, the upgrade failure is documented; export/restore path is verified.

## B. Daily command centre
- [ ] Daily intention persists after closing/reopening the app.
- [ ] One, two and three priorities can be added; a fourth is blocked with a clear explanation.
- [ ] Priority completion changes the daily progress percentage.
- [ ] Habit completion and timed target completion update progress correctly.
- [ ] Tasks due today are included in the denominator; unrelated backlog tasks are not.
- [ ] Completed tasks are counted once; reopening a task removes today's completion.
- [ ] Overdue tasks and incomplete habits are identified correctly.
- [ ] Recommended next action changes when the weakest habit or overdue item changes.

## C. Trackers and timers
- [ ] Add, rename, reorder, resize and delete a tracker area.
- [ ] Add daily-check and timed trackers.
- [ ] Start, pause, resume and finish a timer; recorded minutes persist.
- [ ] Verify the timer across screen lock and app background/foreground transitions.
- [ ] Verify streak and seven-day summaries at date boundaries.

## D. Notifications
- [ ] Android 13+ permission prompt appears and denial is handled clearly.
- [ ] Android 12+ exact-alarm permission status is checked and settings handoff works.
- [ ] Test notification appears while app is foregrounded, backgrounded and closed.
- [ ] Test notification produces the bundled sound and vibration with channel sound enabled.
- [ ] Daily check-in repeats on the next day.
- [ ] Tracker reminder repeats while the habit remains incomplete.
- [ ] Completing a habit and reopening the app removes its pending reminder for that day.
- [ ] Task, calendar and bill reminders fire at the selected local time.
- [ ] Editing/deleting a reminder replaces/cancels only that reminder.
- [ ] Reminder schedule survives reboot where supported by the plugin/device.
- [ ] Check behavior with battery optimization enabled and disabled.
- [ ] Check notification channel sound/importance after changing Android settings.

## E. Goals, calendar and finance
- [ ] Create, complete and reopen goals and milestones.
- [ ] Calendar event creation, deletion, date and time sorting work.
- [ ] Expense and income validation rejects non-positive amounts.
- [ ] Monthly budget, expense totals, remaining amount and category summaries are correct.
- [ ] Savings goal target/current values validate; display clamps to 100% without changing the saved amount.

## F. Backup and privacy
- [ ] Export JSON backup to a user-accessible location.
- [ ] Restore a valid backup after confirmation.
- [ ] Invalid JSON, missing `boxes`, and files over 5 MB are rejected without changing current data.
- [ ] Confirm data remains local and no external analytics/ad SDK is present.

## G. Accessibility and usability
- [ ] Screen reader announces navigation, buttons and completion state.
- [ ] Focus order is logical with keyboard/switch access.
- [ ] Large system font does not hide primary actions.
- [ ] Dark, light and system themes remain readable.
- [ ] Reduced-motion preference is respected.
- [ ] Touch targets are usable on compact and large phones.

## Release gates

A release should not be called production-ready until all critical tests in A, B, D and F pass on at least two Android versions and at least one non-Pixel/OEM Android device. Record known device-specific limitations and provide a signed release AAB for Play distribution.
