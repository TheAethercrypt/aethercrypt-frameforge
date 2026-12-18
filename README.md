# The Aethercrypt: Frameforge — v0.3.0 (combined 0.2 + 0.3)

A Flutter project for a free, local-first Android and desktop video-editing application.

## Included in this build

- Aethercrypt gothic workspace, responsive desktop/mobile layouts, and mobile portrait/landscape workspace setting.
- Import local video and image media into the app's private documents folder.
- Draggable media archive.
- **Multi-track timeline with user-created, unlimited layers**: drag media onto an existing lane to place it there; drag media onto the bottom "DROP HERE TO CREATE ANOTHER LAYER" area to create a new lane and place the media. Use the + layer button to create an empty lane.
- Multiple clips can be placed on each lane. Placement time is calculated from the horizontal drop position.
- Track mute/visibility/lock toggles (timeline state controls; not yet reflected in final render).
- Clip source in/out, opacity/scale/rotation properties, and saved keyframe data for position/scale/opacity/rotation.
- Project save/open in `.aetherforge` JSON format and automatic local autosave.
- Export selected video source clip to MP4 with aspect-ratio and quality options.
- Update checker architecture using GitHub Releases API. It checks version and opens the release page; it does not silently install updates.

## Important honest limitations

This is an advanced editor foundation, not yet a full compositing/rendering engine. The current Export command renders the **selected video clip only**. On Android it uses the included FFmpeg Kit package; on desktop it calls an installed `ffmpeg` executable, which must be available on PATH. It does not yet composite all timeline layers, render images/text/overlays, mix multiple audio tracks, apply keyframe animation, or bake track mute/visibility into output. Keyframe points and clip properties are stored in the project for the upcoming renderer. Audio import/mixing is also not wired yet. Do not treat the timeline preview as a final rendered composite.

## Requirements

- Flutter SDK (use a current stable release compatible with the packages below).
- Android Studio + Android SDK for Android.
- For Windows desktop: Visual Studio 2022 with **Desktop development with C++** workload.
- VS Code with Flutter and Dart extensions is recommended.

## First setup

1. Extract the ZIP.
2. Open the `Aethercrypt_Frameforge_v0.3` folder in VS Code.
3. In the VS Code terminal run:

```bash
flutter doctor
flutter create . --platforms=android,windows,linux,macos
flutter pub get
flutter run
```

If `flutter create .` asks to overwrite files, preserve `lib/main.dart` and `pubspec.yaml`. Let Flutter generate the platform folders. For Windows run `flutter run -d windows`; for Android connect a phone with USB debugging enabled or start an emulator, then use `flutter devices` and `flutter run -d <device-id>`.

## Build outputs

Android APK:

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`.

Windows:

```bash
flutter build windows --release
```

Output: `build/windows/x64/runner/Release/` (architecture may vary).

## Update system setup (important before publishing)

1. Create a public GitHub repository for Frameforge, for example `TheAethercrypt/aethercrypt-frameforge`.
2. In `lib/main.dart`, set `updateRepository` to the exact `OWNER/REPOSITORY`.
3. Publish releases with semantic version tags such as `v0.3.0`, `v0.4.0`, `v1.0.0` and attach the Android APK / desktop installer or archive to each release.
4. Users tap **Check for updates**; the app checks GitHub Releases and opens the release page if a newer version exists. Android installation and desktop installer confirmation are handled by the operating system/user.

### Keeping users' projects during updates

- Keep the same Android `applicationId` and sign every Android release with the **same release keystore**. Never distribute a differently signed APK as an in-place update.
- Keep app data in the app documents directory (the project/media/autosave folders are stored there, not inside the install directory).
- Never tell users to clear app data or uninstall before updating. Install a compatible update over the existing installation.
- Back up the release keystore securely. If it is lost, Android cannot install future APKs as updates over the existing app.
- For desktop, install over the same application location while leaving the user's Documents/AppData data folder untouched.
- If project JSON changes in future versions, increment `schemaVersion` and write migration code before loading older projects. Do not simply delete old project data.

## Notes on signing Android releases

Flutter's debug APK is not suitable for public release. Create a release keystore and configure `android/key.properties` and the Gradle signing config following the official Flutter Android deployment guide. Do not commit the keystore or passwords to GitHub. The same keystore must be used for all future APK updates.

## Package/licensing note

This build uses `ffmpeg_kit_flutter_new_video`. Review the package's current availability, supported platforms, FFmpeg build configuration, and applicable FFmpeg/library licensing notices before publishing. Keep all required notices with distributed binaries. The project is free to use; that does not automatically make every bundled codec/library license-free for every distribution scenario.
