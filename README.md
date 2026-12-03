# PacersBrowser (Android Port)

Kotlin + Jetpack Compose port of `PacersBrowser` (`com.custom.v2.pacersbrowser`).

## Building the APK

### Option 1: GitHub Actions (No local Android Studio required)
1. Push this folder to a GitHub repository.
2. Open **Actions** > **Build Android APK** > **Run workflow**.
3. Download the `PacersBrowser-APK` artifact (`app-debug.apk`).

### Option 2: Android Studio (Local)
1. Open this folder in Android Studio (Koala / Ladybug or newer, JDK 17).
2. Let Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Platform Notes
- **Dual-camera (`1x` + `0.5x`):** Uses Android `Camera2` concurrent camera APIs (Android 11+) when supported by the device hardware, automatically falling back to the primary lens if concurrent streaming is unavailable.
- **Privacy Indicator:** Android 12+ enforces a system-level camera/microphone indicator dot that apps cannot hide; the toggle controls immersive status bar hiding during browser sessions.
