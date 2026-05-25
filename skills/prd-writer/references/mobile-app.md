# Mobile Application PRD Template

Use when the product is a native (iOS Swift, Android Kotlin) or cross-platform (React Native, Flutter) mobile application. Even a hybrid PWA targeting mobile usage often fits better here than under web-app.

This file shows what concrete, specific content looks like for a mobile app — it is not a structural rewrite of SKILL.md.

---

## Common features to consider

Surface these in the Phase 2 interview:

- **Platform targets** — iOS only, Android only, or both; minimum OS versions (e.g., iOS 16+, Android 11+/API 30+)
- **Authentication** — email/password, Sign in with Apple (required by App Store if other social logins exist), Google Sign-In, biometric (Face ID / Touch ID / fingerprint), passcode
- **Offline behavior** — what works without network, sync strategy when connection returns
- **Push notifications** — APNs (iOS) and FCM (Android); permission ask timing, notification categories, deep linking
- **Background tasks** — sync, location tracking, audio playback, downloads
- **Camera & media** — capture photo/video, library picker, image cropping
- **Location** — foreground only vs background; precise vs approximate (iOS 14+); permission rationale
- **Deep linking & universal links** — open the app from URL, restore navigation state
- **App Store / Play Store** — IAP (in-app purchase), subscriptions, app review guidelines
- **Onboarding** — welcome screens, permission requests, sign-in flow
- **Settings** — account, notifications, privacy, about/legal
- **Accessibility** — VoiceOver/TalkBack, Dynamic Type, contrast

---

## What "specific" looks like — mobile app capabilities

> Bad: "Users can take photos."

> Good: "Tapping the camera button opens the system camera UI. On first tap, the app requests camera permission with a rationale: 'To attach photos to reports.' Captured photos are JPG, max 4096×3072, compressed to ≤ 2 MB. Photos are stored locally in the app sandbox and uploaded when on Wi-Fi or 5G; on cellular below 5G, the user is prompted before upload. Up to 10 photos per report. The user can review, reorder, and delete photos before submission."

> Bad: "Offline support."

> Good: "All read views (feed, profile, detail screens) are usable offline using the last cached data, marked with a 'last updated X minutes ago' indicator. Writes (post, comment, like) are queued locally and submitted in order when the network returns. A pending-action badge appears in the navigation bar. If a queued write fails after 3 server-side retries (network is fine but server rejects), the user sees a notification with edit/discard options. Cache TTL: 7 days for feed items, 30 days for profile data."

Always specify:
- App launch time targets (cold start < 2s, warm start < 1s on mid-tier devices)
- Memory footprint targets (e.g., < 200 MB resident)
- Battery impact considerations for background tasks
- Network strategy (Wi-Fi only vs cellular allowed, with user override)
- Specific permission strings (iOS Info.plist usage descriptions)
- Behavior on the specific lifecycle events (backgrounded, returned to foreground, killed, low-memory warning)
- Tablet vs phone behavior if both supported

---

## Common Foundation features for mobile apps

Almost always Foundation in Section 8 Part 2:

- **App scaffolding** — Xcode/Android Studio project setup, navigation framework (SwiftUI/UIKit, Jetpack Compose/XML), base theme, launch screen
- **Authentication & session** — keychain/keystore credential storage, session token refresh, biometric unlock wiring
- **API client layer** — networking abstraction, auth header injection, retry/backoff, offline queue
- **Local storage** — Core Data / SwiftData / Room / Realm / SQLite setup, base entities, migration strategy
- **Push notification setup** — APNs/FCM registration, token refresh, notification handler dispatch

Sometimes Foundation:
- **Analytics & crash reporting** — if many features depend on event tracking conventions
- **Feature flag system** — if used to gate releases per feature

---

## Error Handling — common mobile scenarios

- **No network** — distinguish "no connection" from "server unreachable"; offer offline mode where applicable
- **Slow network** — show progress with cancel option after 2s; never block UI indefinitely
- **Background timeout** — long uploads interrupted when app is backgrounded; resume on return, or use background URLSession (iOS) / WorkManager (Android)
- **Permission denied** — link to Settings to re-enable; show what feature is blocked
- **Storage full** — graceful failure on save, prompt user to free space
- **Auth token expired** — silent refresh; if refresh fails, return to login while preserving navigation intent
- **Low battery / low power mode** — disable expensive features (high-frequency location, background sync) per platform guidance
- **App version too old** — server returns 426; in-app prompt to update with link to store

---

## Cross-Feature Integration — mobile examples

- "Push notifications from F04 deep-link into the correct detail screen (F02 or F05) with full navigation stack restored"
- "Logging in via F01 unlocks biometric access for F02-FNN across app restarts"
- "Photos captured in F03 are immediately available in the attachment picker of F06 without re-import"
- "Logging out in F01 clears all locally cached user data (F02, F05, F08) and resets the offline queue"
- "Receiving a remote notification in F04 while the app is foregrounded routes to in-app notification banner (F11), not the system tray"
