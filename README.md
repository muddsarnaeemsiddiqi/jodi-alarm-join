# Jodi Alarm â€” Join Page

Public landing page + join redirect for the **Jodi Alarm** Android app.

- **Live page:** https://muddsarnaeemsiddiqi.github.io/jodi-alarm-join/
- **App repo (private):** https://github.com/muddsarnaeemsiddiqi/jodi-alarm
- **Latest APK:** https://github.com/muddsarnaeemsiddiqi/jodi-alarm-join/releases/latest

## What is Jodi Alarm?

Jodi Alarm is a free Android app to **share alarms** with friends, family or your partner.

- No account, no subscription, no ads, no tracking.
- Send an alarm from your phone and it rings on every phone in the group.
- When they snooze or dismiss it, you get a status notification back.

## Features

- **Multiple groups** â€” a separate group, code and alarms for each friend or family member.
- **Send to one person or everyone** â€” pick a contact chip or the whole group.
- **Scheduled alarms** with an optional message, plus **Ring now** for instant ringing.
- **Delivery confirmation** â€” see who received your alarm.
- **Delete options** â€” delete for yourself, for others, or everywhere.
- **Member list** â€” see everyone who joined a group.
- Alarm tone, volume, vibration, loop, snooze (5/10/15/20 min).
- Full-screen alarm that rings even if the app is closed.
- Zero tracking, zero analytics, zero ads.

## How it works

A group is one shared code. The code derives an ntfy.sh topic and an AES-GCM encryption key. Messages are encrypted on your phone and decrypted on the receiver's phone. The receiver sets an exact alarm via AlarmManager; when it fires, a foreground service plays the tone and opens the alarm screen. Internet is needed only when sending; alarms ring offline.

## Releases & changelog

### v1.2.44 - show PIN on alarm screen
- PIN-protected alarms now show the PIN on the ringing screen (for example: **PIN to dismiss: 1234**).
- Dismiss still requires entering the matching PIN. Snooze still works normally.

### v1.2.43 - PIN prompt fix
- Fixed a bug where a PIN-protected alarm rang but dismissed normally, without asking for the PIN.
- The PIN is now carried through the alarm schedule, pre-alarm guard and ring path, so the alarm screen asks for it.
- Notification swipe/tap now opens the PIN screen for protected alarms. The notification Dismiss button is hidden for them, so it cannot be used to skip the PIN.
- Older already-scheduled alarms also recover their PIN from stored alarm data.

### v1.2.42 - optional PIN protection for alarms
- **Optional dismiss PIN** for local and group alarms. Set a custom PIN when creating or editing an alarm.
- When the alarm rings, the PIN field appears on the alarm screen. **Dismiss** works only when the entered PIN matches. Snooze still works normally.
- For group alarms, the PIN is sent with the alarm so the ringing phone asks for the same PIN.
- Alarm cards show a small **PIN protected** label when a PIN is set.

### v1.2.41 - dismissing a repeating alarm keeps it
- **Fixed: dismissing a repeating alarm deleted it.** The alarm now stays in the list and rings again on the next selected day, for both local and group alarms.
- Snoozing a repeating alarm now rings one temporary snooze copy and keeps the original daily/weekly schedule at its original time.
- One-off alarms still disappear after they ring and are dismissed.

### v1.2.40 - repeat options for group alarms
- **Group alarms can repeat.** The group composer now has the same **Repeat** picker as local alarms: Once, Daily, Weekdays, Weekends, or any custom set of days.
- The chosen repeat days travel with the alarm to every phone in the group, so each phone schedules the next matching day and keeps repeating.
- Received group alarms show the repeat label on their card, and editing a group alarm also lets you change its repeat on this phone.
- A one-off group alarm still works exactly as before.

### v1.2.39 - choose Local or Group from +, also-ring status
- The main **+** button now opens a chooser: **Local alarm** or **Group alarm**. Local opens the local composer; Group opens the group/member picker. If no group exists, Group is disabled with a short hint.
- Sent group alarm cards now show whether **Also ring on my phone** was on: green **Also rings on this phone**, or grey **Rings on their phones only**.
- This keeps the cleaner v1.2.38 Group tab and the group dropdown inside Send alarm / Ring now.

### v1.2.38 - cleaner Group tab, group choice inside the dialog
- **Home Group tab simplified.** Group chips and the selected group card are gone; the tab now lists all group alarms together with less clutter.
- **Send alarm / Ring now** now start with a Group dropdown. Choose the group first, then pick Everyone or one member from that group.
- Member chips and the delivery text update immediately when the group changes, so alarms still go only to the chosen person or to the whole group.
- Group alarm cards are shorter: sender and repeat text remain, while the selected group name is no longer shown on the Home tab.

### v1.2.37 - pre-alarm guard: alarms ring even in deep sleep
- **New pre-alarm guard service.** A small foreground service starts ~10 minutes before each alarm, keeps the CPU awake and rings at the exact alarm time by itself. Aggressive battery savers (Infinix XOS, MIUI, Realme) can no longer hold back the alarm until you touch the phone.
- **Maximum reliability switch** in Settings starts the guard 30 minutes before each alarm instead of 10. More battery, but the hardest alarms cannot be missed.
- Main alarm, +90s backup and guard now share one ring path with one de-duplication check, so an alarm can never ring twice.
- Guard stops instantly on dismiss, snooze or delete.
- New diagnostics events: `guard-start`, `guard-ring`, `guard-skip`, `pop` (alarm screen opened) and duplicate skips. `fired` events now include `doze`, `screen` and which path rang it (`guard` / `main` / `backup`), so a missed alarm can be diagnosed remotely.

### v1.2.36 - late-alarm detection + per-device diagnostics
- Diagnostics now has **Send to developer** and **Auto-send alarm events**: reports go to a private inbox, so every phone's real delay is visible without copying logs.
- Alarms that fire late are logged ("scheduled 06:01, late 12m") and reported.
- Every alarm gets a **+90s backup alarm** so a delayed first broadcast cannot silence it; a guard prevents double-ringing.
- AlarmClock show-intent is now a real activity (some OEMs ignore a null one).
- Direct-boot aware receivers, reschedule on time/timezone change, and expired repeating alarms are restored after reboot.
- Local (this-phone-only) alarms are now dismissed/snoozed in the local list instead of the group list.

### v1.2.35 - repeating alarm reliability
- Repeating alarms now reschedule (repeatDays was missing in PendingIntent extras; storage recovery was filtering expired alarms).
- Switched to setAlarmClock for reliable firing on aggressive OEM ROMs (Infinix XOS).
- Boot restore now recovers expired repeating alarms.

### v1.2.34 - system back in permissions/diagnostics
- System back button now works inside Permissions and Diagnostics screens.

### v1.2.33 - system back navigation
- System back button now navigates Settings sub-screens (Permissions/Sound/Groups) one level at a time instead of exiting the app.
- Snooze and other dialogs close on system back.

### v1.2.32 - compact settings + shareable log
- Settings compact: 7 rows; Permissions / Alarm sound / Groups moved into submenus.
- Snooze is now a small dialog instead of inline chips.
- Diagnostics gained "Share log" button (shares event log + permission status).
- No features removed, only reorganized.

### v1.2.31 - repeating alarm fix
- Fixed repeating alarms not rescheduling (repeatDays missing in intent extras). Repeating alarms now reschedule and no longer disappear.

### v1.2.30 - trace alarm auto-deletion
- Auto-start button now opens the Infinix "Phone Master" auto-start page directly.

### v1.2.27 â€” auto-start shortcut
- New "Auto-start" row in permission setup and Settings that opens the OEM auto-start page (Infinix/Xiaomi/Oppo/Vivo).

### v1.2.26 â€” report cleanup
- "Clear delivered" and "Clear all" buttons in the sent messages report.

### v1.2.25 â€” update check fix
- Update check now tolerates a BOM/whitespace in latest.json.
- GitHub Pages serves files raw (.nojekyll) to avoid encoding changes.

### v1.2.24 â€” message delivery reports
- "Sent messages" screen shows pending / received-by status for each custom message.
- Delivery confirmations arrive automatically.

### v1.2.23 â€” custom messages + reliability
- Custom group messages: send a text to everyone or one member; arrives as a notification with a beep (no alarm screen).
- Duplicate alarms after reconnects are ignored.
- Local alarms and missed repeating alarms restored after reboot.
- One-off alarms can be set for a specific future date.
- "Test alarm sound" button in Settings.
- New message notification channel with its own sound.

### v1.2.22 â€” startup permission setup
- Permission screen opens automatically at app start and walks through every needed permission.
- "Allow all permissions" button added in Settings.

### v1.2.21 â€” edit, delete and repeat days
- Tap an alarm to edit time, message and repeat days; Delete button on every card.
- Frequency: Once, Daily, Weekdays, Weekends or custom Monâ€“Sun days.
- Repeating alarms reschedule automatically after ringing.

### v1.2.20 â€” update check fixed
- "Check for updates" no longer fails with HTTP 403; it reads `latest.json` from GitHub Pages (no rate limit).

### v1.2.19 â€” previous colour scheme restored
- Same new layout as v1.2.18, but the original Material dark colours are back (lavender accents, solid cards, no gradient).

### v1.2.18 â€” new UI design
- Whole app UI redesigned to match the new mockup.
- One pill-style Local/Group switcher (no more duplicate tab row); counts always match the list.
- Bottom navigation: Alarms, Groups, Settings. Settings is an icon in the top bar.
- Round + button above the bottom bar for a new local alarm.
- Alarm cards with big 24-hour time, label, meta line and purple toggle; disabled alarms fade to 50%. Delete is long-press.
- Group tab: group chips, purple group card with monospace code and Select / Share / Copy / Rename / Delete, "UPCOMING (GROUP)" section, green/amber delivery status, compact Send and Ring buttons.
- Dark purple gradient theme, cleaner 16dp spacing, scrollable lists with room for the FAB and bottom bar.

### v1.2.10 â€” in-app update download
- Update now downloads inside the app via DownloadManager (no Chrome / browser).

### v1.2.9 â€” group list fix
- Delete button no longer wraps to a second line in the group list.

### v1.2.8 â€” auto-fill group name
- Joining via a shared link now auto-fills the group name.

### v1.2.7 â€” update check fixed
- In-app update check uses the public channel, works without GitHub login (fixes HTTP 404).

### v1.2.6 â€” check for updates
- Settings â†’ Check for update queries GitHub and offers a one-tap download.
- Share text now includes the group name.

### v1.2.5 â€” contacts & sender name
- Send to one person or everyone via a contact chip list.
- Sender name shown on the alarm screen and notification.

### v1.2.4 â€” delete options
- Sender can delete for themselves, for others, or everywhere.
- Receivers can only delete their own copy.

### v1.2.3 â€” member list & delivery confirmation
- Group card lists all joined members.
- Delivery confirmation: see who received your alarm.

### v1.2.2 â€” English UI & no double sound
- Whole app in English.
- Ring now no longer rings on your own phone unless "Also ring on my phone" is on.
- No overlapping sound: notification channel is silent, only the ring service plays.
- WhatsApp share sends a clickable https link.

## Install

1. Download the latest APK.
2. Install it (allow unknown sources).
3. Open the app â†’ enter your name â†’ Create a new group or Join with a code.
4. Share the code with the Share button (WhatsApp / email).
5. Allow: Exact alarm, Full-screen alarm, Display over other apps, Notifications, Battery optimization off.

Updates install over the old version; your data stays.

## Links

- Download latest APK: https://github.com/muddsarnaeemsiddiqi/jodi-alarm-join/releases/latest
- Source code: https://github.com/muddsarnaeemsiddiqi/jodi-alarm
- Join page: https://muddsarnaeemsiddiqi.github.io/jodi-alarm-join/
