# Upstream source baseline

This repository starts from the official F-Droid Client GitLab repository:
https://gitlab.com/fdroid/fdroidclient

The imported upstream `master` commit is frozen at `d2cf05bb7805cc2a8544ae76ba6a88cc3e788721` (2026-11-26). The `fastlane` submodule is initialized at the upstream-pinned commit `55dc705cf107cd758777c578ea18df65d71d5e5d`; Git LFS assets are pulled.

Toolchain values are taken from that source revision and its CI configuration:

- Gradle Wrapper: 9.8.0 (`gradle/wrapper/gradle-wrapper.properties`)
- Android Gradle Plugin: 9.4.1 (`gradle/libs.versions.toml`)
- Kotlin: 2.4.21
- Android `compileSdk`: 37
- Upstream CI JDK: 21; app bytecode target: Java/Kotlin 17

The GitHub Actions workflow installs JDK 21 and Android SDK platform/build-tools 37, runs the upstream app assemble and unit-test tasks, and uploads any generated APKs and reports. It does not alter application source or UI. Dependencies and Gradle are not upgraded here; builds use the checked-in Wrapper and version catalog.
