# OpenCut Android (APK wrapper)

Capacitor wrapper that loads the live classic editor from
https://opencut.app in a WebView (`server.url` in `capacitor.config.json`).
There is no bundled/forked web build to maintain, but the app needs an
internet connection. Debug-signed only — sideload, not Play Store.

## Prerequisites

- JDK 21+ (Capacitor 9 compiles with source level 21; JDK 17 fails)
- Android SDK with platform 37 + build-tools 37.0.0, e.g.:

```sh
sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;37.0.0"
```

## Build & install

```sh
npm install
npm run build:apk   # APK: android/app/build/outputs/apk/debug/app-debug.apk
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Set `ANDROID_HOME`/`local.properties` `sdk.dir` and `JAVA_HOME` to JDK 21+
if they are not already configured.
