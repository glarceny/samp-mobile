# SAMP Mobile

An Android client remake for SA-MP (San Andreas Multiplayer). This repository contains the Android launcher and the native client integration for running the mobile game client and connecting to multiplayer servers.

> This is a community project and is not an official product of Rockstar Games or the original SA-MP team.

## What’s in the repository

- **Android launcher** — app entry point, server list, and settings screens.
- **Native client code** — C++ components built with the Android NDK and CMake, including SA-MP-related networking and game integration code.
- **Android app resources** — layouts, graphics, and supporting assets for the launcher.

The app currently targets **ARM64 (`arm64-v8a`)** devices, requires **Android 9 (API 28) or newer**, and uses application version **0.9.2-stenly**.

## Requirements

- Android Studio with Android SDK Platform 36
- JDK 17
- Android NDK `26.2.11394342`
- CMake support through the Android SDK

## Build

Clone the repository:

```bash
git clone https://github.com/glarceny/samp-mobile.git
cd samp-mobile
```

Open the project in Android Studio and allow Gradle to sync. You can also build the debug APK from a terminal with the Android SDK and required NDK installed:

```bash
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/GTA-2.11-debug.apk`.

## Project layout

```text
app/src/main/java/       Android launcher and application code
app/src/main/cpp/samp/   Native client integration
app/src/main/cpp/opus/   Opus audio library
app/src/main/res/        Android layouts and resources
```

## Notes

- This is an Android application project, not a SA-MP server implementation.
- The build is configured for ARM64 only.
- Game files and third-party services may have separate requirements; refer to the project code and their respective terms.

## License

No license file is currently included in this repository. Unless a license is added, the code is not granted an open-source license by default.
