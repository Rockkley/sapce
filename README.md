# НЕОНОВЫЙ РИФТ: ХРОНИКИ

Android WebView wrapper for the standalone HTML5 game.

## Build locally

```bash
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions

The `Android APK` workflow runs on pushes and can be started manually. Download the `neon-rift-android-debug` artifact from the workflow run.

The original game is in `app/src/main/assets/index.html`. Its Tailwind CDN include was removed because the game does not use Tailwind utility classes and the Android build should not need that network dependency.
