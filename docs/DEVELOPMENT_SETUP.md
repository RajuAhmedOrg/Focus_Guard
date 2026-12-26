# Development Setup

This guide will be finalized against the exact Android Studio and SDK versions installed on the maintainer's machine.

## Intended environment
- Android Studio stable channel
- Kotlin and Jetpack Compose
- Android SDK with API 26 minimum support baseline; target SDK selected according to current Play/distribution requirements at release
- Git for version control

## Storage guidance
Keep the new project in a dedicated folder such as `E:\FocusGuard` if that drive is available. Keep it separate from the existing `life assistant android` project. Android SDK/Gradle caches may still use the Windows user profile unless their locations are deliberately configured.

## First build verification
1. Create/open the project in Android Studio.
2. Allow Gradle sync to finish.
3. Run the app on an emulator.
4. Run on a physical device with USB debugging enabled.
5. Record Android Studio, Gradle, AGP, Kotlin, SDK, and device versions in the issue/README when the build is confirmed.

Do not copy arbitrary version numbers from old tutorials; choose a mutually compatible stable toolchain and commit the Gradle wrapper.
