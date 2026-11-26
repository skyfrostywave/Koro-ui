# K0RO UI

Kotlin + Jetpack Compose custom dashboard launcher for Xiaomi/Redmi HyperOS 3 / Android 16.

## Phase 2
- Fully custom dashboard home screen
- Theme selection in Settings: Crimson Obsidian, Midnight Glossy, Pure Obsidian
- Persistent theme selection with Preferences DataStore
- Minimal digital clock
- Wallpaper picker
- Depth-clock layering: background wallpaper, clock, foreground subject
- Automatic person segmentation using ML Kit Selfie Segmentation
- Manual transparent PNG/WebP foreground import

## Build requirements
- Android Studio with JDK 17
- Android SDK 36
- Gradle sync with internet access (ML Kit dependency is downloaded from Google Maven)
- Test on Android 16 / HyperOS 3 hardware

## Run
Open the repository in Android Studio, sync Gradle, then run the `app` configuration. Set K0RO UI as the default Home app when prompted or from Android Settings > Apps > Default apps > Home app.

## Depth clock workflow
1. Open Settings from the dashboard.
2. Choose a wallpaper.
3. Choose **Auto-detect foreground subject** to run ML Kit person segmentation, or import a transparent PNG/WebP.
4. The extracted transparent subject is drawn above the clock, creating the depth effect.

Automatic segmentation is best for clear human portraits. Anime illustrations, unusual characters, complex backgrounds, and multiple overlapping subjects may segment imperfectly. For best results use a manually prepared transparent cutout.

## Limitations
- The clock depth effect is implemented on the launcher dashboard, not the HyperOS lock screen.
- System widgets, weather provider integration, editable shortcut dock, drag-and-drop placement, and icon pack support are future work.
- The sample currently uses text placeholders for the four bottom shortcuts; wiring them to app intents is a next iteration.
- Verify HOME role behavior, gesture navigation, and memory use on the actual Redmi Note 14.

## GitHub update
```bash
git add .
git commit -m "Build custom dashboard, theme settings, and depth clock"
git push
```
