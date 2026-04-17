# TestApp

A minimal Android app built with Kotlin and Jetpack Compose. Shows a greeting and a tap counter.

## Build and install

Requires Android Studio (or the Android SDK + JDK 17).

From the project root:

```bash
./gradlew assembleDebug
```

The APK lands at `app/build/outputs/apk/debug/app-debug.apk`.

To install on a connected device with USB debugging enabled:

```bash
./gradlew installDebug
```

Or open the project in Android Studio and press Run.
