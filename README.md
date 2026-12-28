# НЕОНОВЫЙ РИФТ: ХРОНИКИ

Android WebView wrapper for the standalone HTML5 game.

## Game source

The complete standalone game is bundled as `app/src/main/assets/index.html` and loaded directly by Android WebView. No external CSS framework or network connection is required to start the game.

## Build locally

```bash
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions

The `Android APK` workflow runs on pushes and can be started manually. Download the `neon-rift-android-debug` artifact from the workflow run.
