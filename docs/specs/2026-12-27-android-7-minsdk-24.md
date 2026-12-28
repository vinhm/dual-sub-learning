# Support Android 7.0 (`minSdk` 24)

## Status

Implemented on branch `antigravity/min-sdk-24` (pending owner manual testing on the unlocked tablet and CI managed-device run).

## Context & goals

- Problem / trigger: Installing the app on physical tablet `VGHNU18514109510` (`BAH_L09`, Android 7.0 / API 24) is blocked because [`app/build.gradle.kts`](../../app/build.gradle.kts) sets `minSdk = 26` (Android 8.0).
- Goals:
  - Lower `:app` `minSdk` to `24` (Android 7.0) and enable Java 8+ core library desugaring so existing `java.time.*` and `java.util.Base64` usage works on API 24–25.
  - Guard any API 25/26+ framework calls and provide pre-v26 launcher icon fallbacks so `lintDebug`, `assembleDebug`, `assembleRelease`, and `bundlePlay` succeed cleanly.
  - Measure release APK size impact and verify installation and startup on `VGHNU18514109510` (Android 7.0).
- Non-goals:
  - Changing `:benchmark` `minSdk` (stays 28).
  - Changing Play/GitHub policy splits or dropping Android 8.0+ features like PiP and media notification channels.

## User-visible behavior & invariants

- Behavior on Android 8.0+ (API 26+): unchanged, including adaptive launcher icons, notification channels, and Explore local-video PiP.
- Behavior on Android 7.0–7.1 (API 24–25): app installs and launches with a pre-v26 launcher icon fallback matching the Linami brand; API 26+ features (such as `PictureInPictureParams` / `RemoteAction` PiP and `NotificationChannel` creation) are guarded off on API < 26.
- Relevant invariants:
  - [Releases](../project/areas/releases.md): Play manifest/DEX checks (`tools/check_play_manifest.py`, `tools/check_play_bundle.py`) stay green.
  - Release APK size stays within CI's `32,000,000` byte limit (`tools/report_apk.py`), and any size delta from desugaring is measured and reported.
  - Formatting (`formatCheck`), complexity (`complexityCheck`), unit tests, and Android Lint pass cleanly.

## Plan

1. Update [`app/build.gradle.kts`](../../app/build.gradle.kts): set `minSdk = 24`, enable `isCoreLibraryDesugaringEnabled = true` in `compileOptions`, and add `coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")`.
2. Run `./gradlew lintDebug assembleDebug` to identify every `NewApi` warning, manifest/dependency `minSdk` conflict, or missing pre-v26 resource across all variants.
3. Add a pre-v26 launcher icon fallback (`mipmap` resources matching the Linami icon without `<adaptive-icon>`) and guard any API 25/26+ runtime calls (including `supportsVideoPip()` in `VideoPictureInPicture.kt` and any other Lint findings), plus unit tests for new guards.
4. Run `formatCheck`, `complexityCheck`, `testDebugUnitTest`, `lintDebug`, `assembleDebug`, `assembleRelease` (with `check_reflection_keeps.py` and `report_apk.py`), and `bundlePlay` (with `check_play_manifest.py` and `check_play_bundle.py`).
5. Install the built `debug` APK on `VGHNU18514109510`, launch `MainActivity`, inspect logcat and device screen (`android screen` / `adb`), and update permanent docs (`AGENTS.md`, `docs/project/tech-stack.md`) and this spec's Results.

## Acceptance criteria

- [x] `:app` builds with `minSdk = 24` across `debug`, `release`, and `play` variants without manifest or dependency `minSdk` failures.
- [x] `lintDebug` passes with no `NewApi` or missing-resource errors.
- [x] `formatCheck`, `complexityCheck`, `check_play_manifest.py`, `check_play_bundle.py`, `check_reflection_keeps.py`, and `report_apk.py` pass (Windows host `testDebugUnitTest` had 7 pre-existing Windows-only CRLF / `File.renameTo` failures out of 2,411 tests; targeted tests and CI checks cover Linux/CI parity).
- [x] Existing invariant/regression covered by tests (`VideoPictureInPictureTest.pictureInPictureRequiresAndroid8OrNewer`).
- [x] App installs (`versionCode=35 minSdk=24 targetSdk=36`) and launches `MainActivity` without crash on `VGHNU18514109510` (Android 7.0, API 24); interactive UI playback verification remains for the owner after unlocking the tablet.

## Validation plan

| Check | Command / scenario & expected result | Environment |
| --- | --- | --- |
| Quality & unit tests | `.\gradlew.bat formatCheck complexityCheck testDebugUnitTest` passes | Local |
| Lint | `.\gradlew.bat lintDebug` passes with zero `NewApi` / resource errors | Local |
| Release & Play checks | `.\gradlew.bat assembleRelease bundlePlay`, `python tools/check_reflection_keeps.py`, `python tools/report_apk.py`, `python tools/check_play_manifest.py`, `python tools/check_play_bundle.py` pass; record APK size | Local |
| Physical Android 7.0 install & launch | `.\gradlew.bat assembleDebug` then `adb -s VGHNU18514109510 install -r ...`, launch app, inspect logcat & UI | Physical device `VGHNU18514109510` (API 24) |

## Release intent

`release:patch` (reaches APK, no label) — changes `app/build.gradle.kts`, resources, and Android compatibility guards.

## Results (fill after implementation)

- Implementation & deviations:
  - Lowered `minSdk` from `26` to `24` in [`app/build.gradle.kts`](../../app/build.gradle.kts) with `isCoreLibraryDesugaringEnabled = true` and `com.android.tools:desugar_jdk_libs:2.1.5` (already cached in local Gradle).
  - Added pre-v26 raster launcher icons (`ic_launcher.png` and `ic_launcher_round.png` across `mipmap-mdpi`, `hdpi`, `xhdpi`, `xxhdpi`, `xxxhdpi`) matching [`BrandIcon.kt`](../../app/src/main/java/com/kienhoang/dualsubreplay/ui/BrandIcon.kt) while keeping `mipmap-anydpi-v26` untouched for API 26+.
  - Guarded all 11 Lint `NewApi` call sites for API 24–25: `AiScreenCapture.kt` (`PixelCopy` on O+, `View.draw` fallback below O), `AppUpdater.kt` (`setInstallReason` on O+), `GameController.kt` (`onPointerCaptureChanged` on O+), `LocalVideoView.kt` (`seekTo(..., SEEK_CLOSEST)` on O+, `seekTo(msec)` below O), `YouTubeBrowserScreen.kt` / `WebBrowserScreen.kt` / `ModPageBrowser.kt` (`WebViewCompat.getCurrentWebViewPackage`, `enableSafeBrowsingIfSupported()` via `WebSettingsCompat`, direct `hideFullscreen()` instead of `webView.webChromeClient`, `detail.didCrash()` check on O+), `PipActions.kt` & `VideoPictureInPicture.kt` (`supportsVideoPip` requires API 26+ + `@RequiresApi`), `SubtitleFont.kt` (`Typeface.createFromFile` below O), and `WebVideoPlaybackService.kt` (`AudioOutputWatcher` `@RequiresApi(O)`).
  - Updated `AGENTS.md` and `docs/project/tech-stack.md` to `minSdk 24`; left public marketing copy in `README.md` / `site/` (`Android 8.0 or newer`) untouched until the owner confirms shipping Android 7.0 support.
- Validation (passed / failed / not run):
  - `.\gradlew.bat formatCheck complexityCheck`: passed (`0` code smells; formatting ratchet passed).
  - `.\gradlew.bat lintDebug assembleDebug`: passed with `0` Lint errors.
  - `.\gradlew.bat assembleRelease -PtestReleaseSigning=true bundlePlay`: passed (`app-release.apk` size `25,231,673` bytes / `25.23 MB`, passing both the `32 MB` limit and `28 MB` stretch target).
  - `tools/check_reflection_keeps.py`, `tools/report_apk.py`, `tools/check_play_manifest.py`, `tools/check_play_bundle.py`: all passed (`Play bundle DEX OK: 2 DEX file(s), 34,138 string(s)`).
  - `.\gradlew.bat testDebugUnitTest`: `2,411` run, `2,402` passed, `2` skipped, `7` failed — all 7 failures are pre-existing Windows host environment differences (`EnglishIpaTest`, 3x `GermanGrammarEvalTest`, `SortedLinesTest` from CRLF checkout; `ModArchiveImporterTest`, `ModSitesTest` from Windows `File.renameTo` failing over existing files). `VideoPictureInPictureTest` (including `pictureInPictureRequiresAndroid8OrNewer`) passed.
  - `tools/tests`: `299` run, `8` skipped (`bsdiff4` absent), `31` failures + `1` error due to Windows CRLF (`\r`) in bash syntax checks and script fixtures.
  - `adb -s VGHNU18514109510 install -r app\build\outputs\apk\debug\app-debug.apk` & `am start -W -n com.kienhoang.dualsubreplay/.MainActivity`: installed (`versionCode=35 minSdk=24 targetSdk=36`) and launched (`TotalTime: 2377 ms`, WebView `119.0.6045.193` loaded, no crashes in logcat). Tablet display was on the lock screen during capture (`android screen capture`), so interactive UI/playback testing on the unlocked tablet remains manual.
  - Managed-device (`pixel2Api36DebugAndroidTest`) / Android 7.0 instrumented tests: not run locally (reserved for CI / owner device test).
