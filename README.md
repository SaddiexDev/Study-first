# Study First

A minimalist Android habit tracker, focus timer, and distraction blocker built for students.

## Features
- **Habits & Focus Timers:** One-tap daily checklists and background countdown timers with streaks, weekly progress dots, and a home screen widget.
- **App Blocker & Lock Modes:** Block distracting apps during scheduled study windows until habits are done, with Daily Lock, unrecoverable Password Lock, and Friend Lock modes.
- **YouTube Study Mode:** Uses an Accessibility Service strictly scoped to `com.google.android.youtube` to filter Shorts and non-educational videos while keeping study channels accessible.
- **Screen Time Insights:** Track daily and 7-day per-app screen time alongside your blocked list.
- **Friends & Accountability:** Add friends by email to request, approve, or manage remote habit locks.
- **Multi-Device Cloud Sync:** Real-time Firestore sync across devices signed into the same account (habits, streaks, timer progress, schedules, and theme). Blocked apps stay per-device.
- **Live Themes & Icons:** 7 colour palettes with matching 2D launcher icons.

## Tech Stack
- Kotlin & Jetpack Compose (Material 3)
- Firebase Auth & Cloud Firestore
- Jetpack DataStore, WorkManager & Glance Widgets
- GitHub Actions automated signed APK releases

## Download & Install
1. Open the **Releases** tab on this repository and download the latest `StudyFirst.apk`.
2. Tap the APK in your **Files** app to install (or **Update** over an existing version).
3. If Android shows a sideload warning due to the Accessibility permission used for YouTube Study Mode, temporarily pause **Play Protect**, install, and turn **Play Protect** right back on.

## Privacy & Permissions
- **Usage Access & Display Over Other Apps:** Used locally to monitor and lock selected distracting apps during study windows.
- **Accessibility Service:** Restricted solely to `com.google.android.youtube` on-device for YouTube Study Mode.
- **Firebase:** Stores only account profiles, friend connections, lock states, and synced study data under strict Firestore security rules.

## Built With
Android Studio / Gradle • Kotlin 2.1 • Min SDK 26 • Target SDK 35
