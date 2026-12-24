# DEEP Android starter project

This project wraps the supplied `deep_native_android_service.kt` in a minimal Android app with a START/STOP screen.

## Build in GitHub (no PC required)
1. Create a new empty GitHub repository named `DEEP-Android`.
2. Upload the **contents** of this ZIP (including the `.github` folder) to the repository root.
3. Add the supplied Kotlin service file at:
   `app/src/main/java/com/example/deepassistant/DeepAssistantService.kt`
4. Open the repository's **Actions** tab and run **Build DEEP APK**.
5. When the workflow finishes, open the run and download the `DEEP-debug-apk` artifact.
6. Extract the ZIP artifact on your phone and install `app-debug.apk`. If Android asks, allow installation from that source.

## Notes
- The app asks for microphone and camera permissions when you tap START. Camera permission is used for flashlight control.
- Voice recognition depends on Android's installed speech-recognition provider and internet/service availability.
- This is a starter build, not a full AI assistant. The provided source only implements a small set of commands (Discord, flashlight, volume, greeting).
- Continuous background listening can be stopped by Android battery management or speech-recognition errors. Use the notification's app controls / STOP button to stop it.
- Keep the foreground notification visible while DEEP is running.
