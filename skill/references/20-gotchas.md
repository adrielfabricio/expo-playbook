---
title: "Library and platform gotchas"
chapter: 20
tags: [gotchas, widgets, react-native, expo-router, firebase, supabase, tanstack, flashlist, gestures, reanimated, expo-ui, notifications, dates, eas, sentry, iap]
applies_to: ["src/**", "app.config.ts", "eas.json"]
related: [07-components-and-design-system.md, 09-navigation-expo-router.md, 10-state-and-data.md, 16-environments-builds-releases.md]
last_updated: 2026-12-23
---

# Library and platform gotchas

Each row cost a real bug in one of the apps. Apply the "Do"; never regress to the "Do not". Versions are those in use on 2026-10-28 (Expo SDK 57–58); re-check against versioned docs after an upgrade.

## React Native and Expo core

| Area | Do | Do not |
| --- | --- | --- |
| Conditional JSX | `{count > 0 && <Node />}` | `{count && <Node />}` — renders `0`; a bare number outside `<Text>` crashes on native |
| Safe area | `SafeAreaView` from `react-native-safe-area-context` / `react-native-screens`, inside `Screen` | `SafeAreaView` from `react-native` (deprecated, no-op on Android) |
| Edge-to-edge Android | Content clears system bars through `Screen`'s insets; keyboard via `react-native-keyboard-controller` | Expect the window to resize for the keyboard, or use the removed `androidNavigationBar` |
| `uuid` | `import "react-native-get-random-values";` as the **first** import of any module calling `uuidv4()` | Call `uuidv4()` without the polyfill — throws at runtime |
| Switch | Wrap in `Toggle` with explicit track/thumb colors; give the iOS switch an explicit `alignSelf` in rows | A bare `Switch` (Android tints the thumb with the system accent; iOS sets `flex-start` on itself) |
| TextInput | Spread type tokens **without** `lineHeight` | Pass `lineHeight` (iOS pushes the value above center) |
| Android release | `android.enableMinifyInReleaseBuilds` + `enableShrinkResourcesInReleaseBuilds` on in `expo-build-properties` (the template ships them **off**), keep rules via `android.extraProguardRules`; raise `org.gradle.jvmargs` to `-Xmx4096m` with a `withGradleProperties` config plugin (the template's 2 GB makes `minifyReleaseWithR8` die with `OutOfMemoryError`) | Hand-edit `android/` (generated) or leave R8 off — see [22-security](22-security.md) |
| iOS 27 SDK | A config plugin adopting the UIScene lifecycle until Expo's template does (remove once it does) | Ship without it — UIKit stops the app at launch before any JS (nothing reaches Sentry) |
| iOS permission strings | When two plugins write the same `Info.plist` key (`expo-image-picker` and `expo-media-library` both write `NSPhotoLibraryUsageDescription`), give both the same string from one constant, and check `npx expo config --type introspect` | Pass `false` to one of them: the plugin that runs last wins and `false` deletes the key, so iOS kills the app the moment the other API asks for it |
| Native modules | New build for any native change (`@expo/ui`, notifications, haptics, store review) | Expect an OTA update or Expo Go to pick it up |
| TypeScript 6 | `types: ["jest"]` (or the runner's) in `tsconfig.json` | Rely on automatic `@types/*` pickup |
| Expo upgrades | `npx expo-doctor` clean, `npx expo install --fix` | Pin a newer package down to silence a mismatch |

## Expo Router

| Do | Do not |
| --- | --- |
| `unstable_settings = { anchor: "(tabs)" }` in the root layout | `initialRouteName` on a `Stack` (replaced in SDK 58) |
| `navigationUtils.safeGoBack(router, fallbackHref)` | `replace("../")` / `href=".."` as "go up" (fails with no history) |
| End a cross-stack flow with `dismissTo(parent)` + `push(target)` | `replace` that leaves the flow in history |
| Custom tab bar items from `state.routeNames` | Map `state.routes` (only visited tabs exist in SDK 58) |
| Navigation APIs from `expo-router` / `expo-router/react-navigation` | Import `@react-navigation/*` directly |
| `web.output: "single"` for local-only web | Switch to `server`/`static` without auditing Firebase/AsyncStorage for SSR |

## Firebase (JS SDK, and React Native Firebase)

| Area | Do | Do not |
| --- | --- | --- |
| Auth persistence | `initializeAuth` + `getReactNativePersistence(AsyncStorage)`, the documented exception to chapter 22's token storage rule | `getAuth()` alone (no session on RN) |
| Google Sign-In | Native `@react-native-google-signin/google-signin` → idToken → `signInWithCredential`; web `expo-auth-session`; `iosUrlScheme` via config plugin; rebuild after plugin changes | `signInWithPopup`; browser OAuth on native Android |
| Apple Sign-In | `expo-apple-authentication` + SHA-256 nonce (`expo-crypto`) → `OAuthProvider("apple.com")` | Omit the nonce |
| Account deletion | Fresh session check → (Apple: reauth + revoke code) → wipe `users/{uid}/**` → `deleteUser` | Delete Auth before data; wipe on a stale session (data gone, account survives) |
| Firestore cache | `memoryLocalCache()` on native, `persistentLocalCache()` on web; surface `isOffline` from `fromCache` | Promise offline reads after a restart; `enableIndexedDbPersistence` |
| Collection groups | Filter by path depth when a subcollection name is reused | Assume `collectionGroup("cards")` hits only one tree |
| Batches | Chunk at ~400 ops (limit 500) | One unbounded batch |
| Security rules | `match /users/{userId}/{collection}/{document=**}`; deploy from the file; test both directions | A bare `{document=**}` under the user (matches the account doc too); edit rules in the console |
| Push (FCM) | Native Firebase config + dev/production build; `expo-notifications` only asks permission, Firebase Messaging owns token and messages | Expect push in Expo Go or the simulator |

React Native Firebase (`@react-native-firebase/app`, `auth`, `firestore`; use it when the app must work offline after a restart):

| Area | Do | Do not |
| --- | --- | --- |
| iOS linking | `expo-build-properties` with `ios.useFrameworks: "dynamic"` and the `@react-native-firebase/app` / `auth` config plugins; a new native build | `disableSPM`; static frameworks (Firebase Apple SDK 13+ is SPM-only); OTA for the change |
| Config per environment | Commit `GoogleService-Info.plist` and `google-services.json` per environment (e.g. `firebase/dev`, `firebase/prd`); `app.config.ts` selects by `APP_ENV` and throws when a file's project id or bundle id / package is not the build's | A shared file for both environments; reading web config from `EXPO_PUBLIC_*` |
| Cache | Default disk cache; `getFirestore(app)`; `terminate(db)` then `clearPersistence(db)` on sign-out and deletion, after the listeners unsubscribed | `clearPersistence` on a live instance; `persistence: false` to avoid a bug |
| Apple revocation | Native `revokeToken(auth, authorizationCode)` before any data is deleted | The JS SDK's `revokeAccessToken` (web popup flow) |
| Account deletion | Force a token refresh first (`getIdToken(true)`): offline the wipe reads the disk cache and would clear only the cache | Trusting `getDocs` to fail offline |
| Migrating from the JS SDK | The JS session cannot reach the native Auth without a server issuing a custom token: accept one sign-in, keep the uid, drop the old `firebase:*` AsyncStorage keys | Building a handoff nobody asked for |
| Tests | Mock `@react-native-firebase/app` and the module under test in `jest.setup.js`; keep the JS SDK only for the rules tests and lint-ban it in `src/` | Letting Jest load the native modules |

## Supabase

| Do | Do not |
| --- | --- |
| Upload an `ArrayBuffer` from `fetch(uri)` | Pass a `Blob` (uploads an empty object and reports success) |
| Confirm sign-up / reset with the e-mail **code** (`verifyOtp`) typed in the app | Send a link (lands on the Site URL; the app has no web origin) |
| Private buckets: store the object key, read with a signed URL | Store a URL or `getPublicUrl` for private data (signed URLs expire) |
| Multi-step writes through an RPC (one transaction) | Two client calls whose partial failure leaves inconsistent rows |
| Retry `unauthorized` once (token refresh race) | Treat every 401 as final |
| Import `@supabase/supabase-js` only in `core/supabase` and `data/*.api.ts` | Reach the client from screens/hooks |

## Data, state, forms

| Area | Do | Do not |
| --- | --- | --- |
| TanStack on native | `startAppFocusSync()` feeding `focusManager` from `AppState` | Rely on the `window` focus listener |
| Optimistic updates | Rollback in `onError` | `setQueryData` without rollback |
| Zustand + TS | `create<T>()((set) => …)` | `create<T>((set) => …)` |
| react-hook-form | `Controller` + `render` | `register()` |
| react-hook-form, clearable field | The field component clears to `null`; the schema is `.nullable()` (chapter 11) | `undefined` — the field shows its mount-time default again and submits `undefined`, which an omit-undefined mapper saves as "unchanged" |
| FlashList v2 | Omit size estimation props; separators via `ItemSeparatorComponent` | `estimatedItemSize`; `gap` on content |
| FlashList v2 grids | Keep every cell of a row the same height after its first layout (one-line names, fixed slots, state borders on an absolute overlay) — chapter 24 | Text that wraps, or a border width that changes with state, in a `numColumns` cell: rows keep stale heights and cells overlap |
| FlashList v2 with a header that grows | `maintainVisibleContentPosition={{ disabled: true }}` when `ListHeaderComponent` changes height after the first layout (a month grid, a notice that appears) and the list should open at its top | The default, which is on in v2: the list keeps the first visible row in place, so a taller header pushes the content up and the screen opens scrolled, with no scroll event fired |
| Infinite animations | Run them only while the screen is focused and the app active (`cancelAnimation` on blur) — chapter 24 | An ambient animation on every mounted screen of tabs and stacks |
| Drizzle + FTS5 | Re-append the virtual-table statement after regenerating migrations; test asserts it | Trust `drizzle-kit generate` (it cannot express virtual tables) |

## Gestures, animation, `@expo/ui`

| Area | Do | Do not |
| --- | --- | --- |
| Gesture Handler 3 | Hooks `usePanGesture` / `useTapGesture` / `useCompetingGestures` with `"worklet"` callbacks; compete tap with pan; `failOffsetY` for vertical scroll; negative `hitSlop` to leave the edge to swipe-back | The deprecated `Gesture.Pan()` builder in new code; legacy `Swipeable` (use `ReanimatedSwipeable`) |
| Reanimated + React Compiler | `sv.get()` / `sv.set(v)`; start a multi-value change in one `scheduleOnUI`, report back with `scheduleOnRN` | `sv.value = …` outside a worklet (flagged by `react-hooks/immutability`) |
| Bottom sheet (community) | `@expo/ui/community/bottom-sheet` via `AppBottomSheet`, `BottomSheetModalProvider` at the root, `enablePanDownToClose`, snap points from tokens | `@gorhom/bottom-sheet`; custom backdrops; mounting the sheet conditionally |
| Bottom sheet (native `BottomSheet`) | Explicit `snapPoints`; wrap content in `RNHostView` (presented in its own view controller) | Omit snap points (measures RN children wrongly); omit `RNHostView` (no `Pressable` fires) |
| Android native sheet | Two states only (half/full); short content uses `enableDynamicSizing` with a capped scroll | Expect percentage snap points on Android |
| `MenuView` | Trigger is not a touchable; pass the parent's measured width for full-width triggers | Wrap the trigger in a Pressable |

## Home-screen widgets (WidgetKit, Glance)

A widget is drawn by the system outside React Native, so the first decision is who renders it. Decide by what a tap must do and where the data comes from, and compare every row before writing native code (checked on 2026-12-22; read each library's current docs again, they move fast).

| Option | Fits | Limit that rules it out |
| --- | --- | --- |
| `expo-widgets` (SDK 58) | Display and tap-to-open on iOS, with content the app pushes | A button's `onPress` only returns new props, with no asynchronous work, so it cannot call a server; Android is partial |
| Voltra (`@use-voltra/*` 2.9) | JSX on both platforms, Live Activities, content fetched on a schedule from an endpoint with a token the app hands over | On Android every button opens the app; on iOS a tap wakes the app and reaches a JS listener with a few seconds to run |
| `react-native-android-widget` 0.26 | Android widgets in JSX whose taps run a JS task in the background, network included | Android only; the widget is an image of the rendered views, so it can be scaled when the launcher reports a wrong size; every tap needs the JS runtime |
| Native: SwiftUI through `@bacons/apple-targets`, Jetpack Glance in a local Expo module | A tap that writes to the server without opening the app on both platforms, reads with the app's own session, per-widget configuration | Two implementations of the same rules: pin them with shared fixtures, and every change needs a new build |

Default: a library when the widget only shows content or opens the app; native when a tap must write to the server on both platforms. Record the choice and the rejected options in the app's docs.

| Do | Do not |
| --- | --- |
| A row that marks something is `Button(intent:)` with `.buttonStyle(.plain)` and `.contentShape(Rectangle())` on its label | Put `.invalidatableContent()` on the button's label: the tap falls through to `widgetURL` and opens the app instead of running the intent |
| Sort a list the app and the widget both draw with the same tie-break (status, time, kind, then id) in JS, Swift and Kotlin, pinned by shared fixture files every side's tests read | Rely on `order by time` alone: the server returns ties in no fixed order, and two different reads (the app's and the widget's) show them in two orders |
| Answer every id in a widget's `EntityQuery.entities(for:)`, with a placeholder for an entity that is gone, and let the widget say so | Filter by what still exists: the system turns a missing id into no choice, and the widget of a removed item silently shows everything |
| Merge a finished read with the cache as it is when saved: keep a tap or a mark made while the read ran, and refuse an older read over a newer one | Overwrite the cache with the answer: leaving the app starts a read just when the person taps the widget, and the tap is lost |
| Test taps on the iOS Simulator with `idb ui tap`: intents run as on a device | Read the screen right after a tap as the result: the simulator keeps the tapped widget dimmed with its old content (Apple's own widgets too) until the page is shown again; read the timeline archive or swipe away and back |
| A progress ring in a Glance widget: draw the arc on a `Bitmap` with `Canvas` and pass it as `ImageProvider(bitmap)`, with the number as Glance `Text` on top | Look for an arc or a determinate circular indicator in Glance (`CircularProgressIndicator` is indeterminate only), or bake the number into the bitmap (it stops following the font size) |
| Use the system font in Android widgets, and record it where the app promises one typeface | Bundle a font for them: the launcher ignores it, through Glance `Text` and through a RemoteViews layout's `android:fontFamily` alike |
| `SizeMode.Exact` in Glance when the number of rows depends on the height | `SizeMode.Responsive` for that: `LocalSize` answers one of the declared sizes, so the height never grows |
| Make the tap's check consume its state (the armed row) under a lock, before the request | Check and clear in two steps: two quick taps run two actions and write twice |
| Verify silent pushes (`content-available` only) and Lock Screen widgets on a device | Expect `simctl push` to deliver a data-only push (iOS 27 refuses one with no visible content) or `simctl io screenshot` to show Lock Screen widgets |

## Local notifications (`expo-notifications`)

| Do | Do not |
| --- | --- |
| Schedule only the ~20 nearest (iOS caps 64) and reschedule on every app open | Schedule everything |
| `setNotificationChannelAsync` before scheduling, on the only scheduling path | Forget it — Android 8+ drops the notification silently |
| Inexact alarms; block `SCHEDULE_EXACT_ALARM` | Request the sensitive exact-alarm permission |
| Ask `POST_NOTIFICATIONS` after the first reminder exists, from a user tap | Ask on the first screen |
| Keep sound on in the foreground handler on Android | `shouldPlaySound: false` (suppresses the banner entirely) |
| Recompute in the foreground; reschedule by a fingerprint that includes a format token | Rely on background tasks; cancel and recreate an unchanged set |
| Test on physical devices (one battery-aggressive Android, one iPhone) | Trust the emulator/simulator |

## Dates and time zones

| Do | Do not |
| --- | --- |
| Parse calendar dates as local (`new Date(\`${d}T00:00:00\`)`) in one dates module | `new Date("2026-08-29")` (UTC midnight = previous day west of UTC) |
| `todayCalendarDate()` / `toCalendarDate(date)` | `toISOString().slice(0, 10)` (lint-blocked outside the dates module) |
| Month arithmetic clamped to month end (`addMonths`) | `Date.UTC(2026, 1, 31)` (rolls into March) |
| Validate by round-tripping parsed parts | `!isNaN(new Date(v))` |
| Read the Android Material picker through UTC parts | Local getters on its result |

## EAS, Sentry, store, IAP

| Do | Do not |
| --- | --- |
| `SENTRY_AUTH_TOKEN` as an EAS `sensitive` variable | `secret` (never reaches local builds; the source-map upload then fails the build) |
| `SENTRY_DISABLE_AUTO_UPLOAD=true` on device-only dev builds | Rely on `SENTRY_ALLOW_FAILURE` (read by nothing in `@sentry/react-native` 7.11) |
| Install fastlane (`brew install fastlane`) and CocoaPods on the machine before `eas build --local --platform ios`; check the log's `App version` and `Git commit` before uploading | Expect `eas build --local` to bring its own tools: it fails with `spawn fastlane ENOENT` (the cloud images ship fastlane, the local machine does not) |
| Production `eas` commands through a wrapper that loads the production EAS environment | Plain `eas … --profile production` with a dev `.env`; `eas env:exec` (drops `APP_ENV`, pipes stdio) |
| `owner`/`projectId` written in `app.config.ts` | Read them from `.env` (EAS CLI does not) |
| RevenueCat: App User ID = auth uid; production keys `appl_`/`goog_`; gate through one hook; unknown entitlement keeps current state | `test_` keys in production (fatal); map a failure to "not premium" (locks paying users out); call the SDK from screens; store premium in the database |
| Store review only through the review service's rules | Prompt on launch or from a screen |
| TestFlight / Play internal for IAP QA | Expect IAP in internal `development` builds |
