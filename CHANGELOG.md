# Changelog

## [0.1.28] - 2026-12-31
Requires `abrova-push-android:0.1.28` and `AbrovaPushSDK ~> 0.1.26`.
### Fixed
- Android and iOS: In-app messages sent to specific users ("Users" audience) now reach them when the app sets the user with
  `register(userId)` or `setUserId()` and does not use a signed user token. The user ID saved by an earlier launch is
  used right away. After `clearUserId()` (logout) or when another user signs in, the previous user's messages are
  dropped and the list is loaded again; this also happens when the request to the server fails.

## [0.1.27] - 2026-12-19
Requires `abrova-push-android:0.1.27` and `AbrovaPushSDK ~> 0.1.25`.
### Added
- `notificationTag`: a new notification replaces the visible one that has the same tag (text, image, buttons, data
  and link) and alerts again. An older push that arrives late never replaces a newer one. With
  `notificationTagSilent` it updates quietly. Pushes without a tag, `collapseKey` and `threadId` work as before.
- `AbrovaPush.getInitialAction()`: the notification button that opened the app, with the notification's title, body,
  data and message id. Returned once; null when the app was not opened by a button. Call it after `init`.
- iOS: images in notifications while the app is closed, with a Notification Service Extension in the iOS project.
### Fixed
- Android: the SDK did not compile with current React Native versions (`onActivityResult`, `onNewIntent`).
- Android: a button press was lost when the app was swiped away but its process was still alive. `getInitialAction()` now
  returns it.
- TypeScript: the type definitions now have every method. Before, taps, button presses, the inbox, in-app messages and
  A/B tests were missing.

## [0.1.26] - 2026-11-30
Requires `abrova-push-android:0.1.26` and `AbrovaPushSDK ~> 0.1.24`.
### Fixed
- Android: release apps with R8 / ProGuard (`enableProguardInReleaseBuilds`) never connected.
- Android: release apps with Android Gradle Plugin 9 stopped at launch ("WorkDatabase").
- Android: notifications come back by themselves after Android stopped the app's process and after an update of the app;
  before, they waited until the app was opened.
- Android 8.1 and older: an update of the app ended in a crash in the background.
- Android: after `unregister()`, a restart of the phone no longer connects again.

## [0.1.25] - 2026-11-23
Requires `abrova-push-android:0.1.25` and `AbrovaPushSDK ~> 0.1.24`.
### Added
- In-app messages whose trigger is "App open" or "Session start" now show by themselves. Before, they showed only if
  the app called `triggerInAppOnAppOpen()` itself. Apps that still call it are fine: a second trigger within a few
  seconds is ignored, so nothing shows twice. `autoInAppTriggers: false` in the config keeps the old behaviour.
- `askNotificationPermission: false` in the config: the SDK never asks for permission to show notifications; call
  `AbrovaPush.requestNotificationPermission()` at the moment that suits your app. Default `true` (unchanged).
### Changed
- `onNotificationPermissionChanged` calls back once right away with the current state, then on every change.
### Fixed
- On Android the permission prompt could appear before `init`; it now waits for `init`.

## [0.1.24] - 2026-11-22
Requires `abrova-push-android:0.1.24` and `AbrovaPushSDK ~> 0.1.23`.
### Added
- Notifications turned off: `AbrovaPush.areNotificationsEnabled()`, `openNotificationSettings()` and
  `onNotificationPermissionChanged((enabled) => …)` (checked at init and each time the app comes back to the front).
  The native SDKs also tell Abrova, so the Console shows these devices and why their messages were not seen.
- In-app messages update at once: when you publish or change one in the Console, open apps show it within a minute.
- `InAppMessageContent.position` (`'top'` or `'bottom'`).
### Changed
- The built-in in-app display (native) looks like the Console's preview; see the Android 0.1.24 and iOS 0.1.23 notes.

## [0.1.23] - 2026-11-18

Requires `abrova-push-android:0.1.23` and `AbrovaPushSDK ~> 0.1.22`.

### Added
- Error reports say why (from the native SDKs). With `sendDiagnostics` on (the default), the SDK's own error counts now
  also carry a short reason from a fixed list (for example `timeout`, `dns`, `tls`, a connection or HTTP status code), the
  port and the network type (Wi-Fi or mobile). Never a message, address, user or device detail.
- New error code `1007` (connection setup failed) in `onDetailedError`: a connection that failed while it was being
  set up, before any network traffic. It was reported as `9999` before.

### Security
- Tokens and passwords are never written to the log.

## [0.1.22] - 2026-11-15

Requires `abrova-push-android:0.1.22` and `AbrovaPushSDK ~> 0.1.21`.

### Added
- Chat-style notifications from the native SDKs: a message whose `data` has a `conversationId` shows the sender's
  photo and keeps one conversation together (Android Conversations, iOS communication notifications). Keys: `conversationId` (required), `senderName`, `senderId`, `senderAvatarUrl`, `conversationTitle`, `conversationIsGroup`.
  iOS: call `AbrovaPushServiceExtension.conversationContent` in your Notification Service Extension.

## [0.1.21] - 2026-11-06

Requires `abrova-push-android:0.1.21` and `AbrovaPushSDK ~> 0.1.20`.

### Added
- Notification channels: send with `channelId`; the native SDKs create the Console's channels and show each message
  on its channel. `channelId` and `channel` on the message.

## [0.1.20] - 2026-11-01

Requires `abrova-push-android:0.1.20` and `AbrovaPushSDK ~> 0.1.18`.

### Fixed
- Android: after a device restart, messages sent to this device arrive without the app being opened first.
- Android: a message shown just before the app was closed is confirmed as delivered when it arrives again, so it is not sent repeatedly.

## [0.1.19] - 2026-10-28

Requires `abrova-push-android:0.1.19` and `AbrovaPushSDK ~> 0.1.18`.

### Added
- `showNotificationInForeground` in the config (default `true`): set it to `false` to receive foreground messages only through `onMessage`.
- Opened, clicked and dismissed tracking from the native Android and iOS SDKs: tapping a notification is reported as `opened`, an action button as `clicked`, a swipe-away (Android) as `dismissed`.

### Fixed
- `trackABTestConverted()` and `trackABTestConversion()` no longer fail: the native modules now implement them.
- Android: action buttons open the app on Android 12 and later (from the native SDK).

## [0.1.18] - 2026-10-14

### Added
- `sendDiagnostics` (default `true`): the SDK sends counts of its own errors, by error code, with its requests. Counts only, no personal data. Requires `abrova-push-android:0.1.18` and `AbrovaPushSDK` 0.1.17.

## [0.1.17] - 2026-10-10

### Fixed
- Android 12+: a crash when registration finished while the app was not in the foreground. Requires `abrova-push-android:0.1.17`.

## [0.1.16] - 2026-10-08

### Fixed
- Android: a crash when the connection was closed while it was still opening, for example on a device with no internet. Requires `abrova-push-android:0.1.16`.

## [0.1.15] - 2026-10-02

### Changed
- iOS: requires `AbrovaPushSDK ~> 0.1.16`, which keeps the signed user token in the Keychain instead of UserDefaults.

## [0.1.14] - 2026-10-02

### Added
- Signed user tokens (optional): `tokenProvider` in the `init()` config, `setTokenProvider()`, `setUserToken()` and `onAuthError()`. The same provider you pass to Abrova Chat works here. Without a provider nothing changes.

### Fixed
- iOS: `onNotificationTapped` is now delivered, and `getSubscriptionId()` works.

### Changed
- Requires `AbrovaPushSDK ~> 0.1.15` (iOS) and `abrova-push-android:0.1.15`.

## [0.1.13] - 2026-09-29

### Changed
- Uses native Android 0.1.14 and iOS 0.1.14: faster reconnects (retry capped at 60 s), 30 s keepalive, reconnect when the network returns or the app opens, and optional server-provided connection endpoints.
- Android: native SDK resolved from Maven Central only.

### Fixed
- iOS: the connection now reopens when the app returns from the background.

## [0.1.12] - 2026-09-18

### Added
- A reinstall no longer leaves a ghost device behind: the native SDKs send a hashed per-install
  fingerprint, so the server retires the row the previous install left active.
- Android: optional Firebase Cloud Messaging bridge (`ir.abrova:abrova-push-fcm`).

### Changed
- Requires `AbrovaPushSDK ~> 0.1.13` (iOS) and `abrova-push-android:0.1.13`.

## [0.1.11] - 2026-09-14

### Added
- `autoRefresh` on the `init()` config (default `true`): keeps a registered device up to date on launch.
- The package reports itself as `react-native` with its version (`SDK_VERSION` export).
- iOS: delivery confirmation for foreground notifications.

### Changed
- Requires `AbrovaPushSDK ~> 0.1.12` (iOS) and `abrova-push-android:0.1.12`.

### Fixed
- Android: delivery confirmations were never sent (the package used an older Android SDK).
- Podspec `source` pointed to a non-existent repository.

## [0.1.10] - 2026-08-23

### Added
- The app build number (Android `versionCode` / iOS `CFBundleVersion`) is now sent as a separate device attribute on every `register()` call. Filter on it in the dashboard's segment builder to target specific builds within the same release — useful for hotfix rollouts and staged releases.

## [0.1.9] - 2026-08-23

### Added
- Device attributes (app version, OS version, device model, language, country, timezone) are now sent automatically on every `register()` call. Use them as preset filters in the dashboard's segment builder to target specific app releases, OS versions, locales, or regions — no need to populate metadata yourself.

## [0.1.8] - 2026-08-18

### Fixed
- Android <14: crash on start (0.1.7 regression). Bumped native SDK to 0.1.8.

## [0.1.7] - 2026-08-17

### Fixed
- Android 15+: app crashed at boot (`ForegroundServiceStartNotAllowedException`). Bumped native Android SDK to 0.1.7 which switches the foreground service to `specialUse`.
