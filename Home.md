Welcome to the GlassCalc wiki!

# GlassCalc (`com.eslarioo.glasscalc`)

[![Android CI](https://github.com/eslam-dev1/GlassCalc/actions/workflows/android.yml/badge.svg?branch=main)](https://github.com/eslam-dev1/GlassCalc/actions/workflows/android.yml)

100% free, offline-first Android calculator built with **Kotlin**, **Jetpack Compose**, and adaptive UI scaling.

## Key Highlights
- **Offline-first:** Works completely without network access or account requirements.
- **Adaptive UI:** Scales across phones, foldables, tablets, and system font/display settings using `AdaptiveDisplaySpec`.
- **CI/CD Pipelines:**
  - `android.yml`: Unit tests (`:app:testDebugUnitTest`), debug APK build (`:app:assembleDebug`), and debug APK artifact upload.
  - `android-release.yml`: Base64 keystore decoding, verification, and signed release AAB build (`:app:bundleRelease`) for Google Play.

## Local & CI Verification
- Unit tests: `./gradlew :app:testDebugUnitTest`
- Debug APK: `./gradlew :app:assembleDebug`
- Signed release AAB: `./gradlew :app:bundleRelease --no-daemon`

## Known Notes & Roadmap
- Keep theme state persisted as a single source of truth to prevent cold-start theme flashes.
- Clean up remaining compiler warnings (such as `VoiceInputController.kt`).
- Verify `proguard-rules.pro` under R8 shrinking before publishing to Google Play.

