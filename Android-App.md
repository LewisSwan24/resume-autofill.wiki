**English** · [简体中文](安卓应用)

The app in `mobile/` is built with Capacitor 8: the screens are React, and the parts that need the system (the fill browser, encrypted storage, reminders, the keyboard) are native Java. It runs on Android 10 (API 29) and later.

## Features

| Feature | What it does |
|---|---|
| Home | Paste or tap a job link you just copied, see recent applications and deadlines coming up, switch the active resume |
| Resume and files | The same 19 modules as the extension, with bottom-sheet pickers, the system date picker and autosave |
| Import | Reads PDF and Word resumes on the phone |
| Fill browser | Opens application pages inside the app: tap fill, read the report, undo if you are not happy. Files upload from encrypted storage, and a multi-page form can advance to its last page |
| Tracker | Company, role, status, deadline and fill counts, with a local reminder before the deadline |
| Resume keyboard | A system keyboard that types resume entries where the browser cannot go, such as WeChat mini programs |
| Sharing and shortcuts | Share a link in from another app; long-press shortcuts on the home screen |

## Install the APK

1. Copy `app-dev-release.apk` to the phone and open it.
2. Allow installs from that source when Android asks. Android warns that the app is not from Google Play; that is expected.
3. To use the resume keyboard, open Settings › Resume keyboard in the app and follow the steps.

The fill browser needs an up-to-date Android System WebView. If yours is too old the app says so, and the resume keyboard still works.

## Build from source

You need Node.js with pnpm, JDK 21 and the Android SDK (platform 36). The app imports the fill engine from the repository's `src/`, so install the root dependencies first.

```powershell
pnpm i                      # repository root
cd mobile
npm ci
npm run sync                # builds the screens and the page engine, then copies them into the Android project
cd android
.\gradlew.bat assembleDevRelease
```

| Flavor | Package | Use |
|---|---|---|
| `dev` | `app.raf.dev` | Everyday installs, over the dev app already on the phone |
| `prod` | `app.raf.app` | A separate app for store releases (`assembleProdRelease`) |

Release builds are shrunk with R8, and the version comes from `RAF_VERSION_CODE` and `RAF_VERSION_NAME`. The signing key is read from `keystore.properties`, which lives outside the repository (see `mobile/android/app/build.gradle` for where it is looked up). Without it, build a debug APK with `.\gradlew.bat assembleDevDebug`.

## Tests

| Command | What |
|---|---|
| `pnpm vitest run tests/unit/mobile` | Unit tests for the screens, models and the page bridge (repository root) |
| `.\gradlew.bat testDevDebugUnitTest` | JUnit tests for the native code, including the keyboard's no-network check (`mobile/android`) |
| `npx playwright test --config mobile/e2e/playwright.config.ts` | Device tests on an emulator; set `RAF_SERIAL` to pick the device |

Device tests wipe the app's data and switch the keyboard, so **never point them at a phone you use**. On a real phone, `profile.device.spec.ts` runs only with `RAF_ALLOW_WIPE=1`.

The GitHub Actions workflow "Mobile Release Build & Security Checks" runs on pushes to `main` and `feat/**` and on pull requests to `main`. It runs the native unit tests and builds the shrunk prod APK and AAB.

## Limitations

- There is no iOS app yet.
- Sites that allow only WeChat login cannot be signed into inside the app's browser. Most campus sites also take a phone number; otherwise use the resume keyboard inside WeChat.
- The resume keyboard has no Chinese input, and inside web pages it cannot tell a verification-code box apart, so it offers resume entries there too.
