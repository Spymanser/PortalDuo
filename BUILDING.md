# Building PortalDuo

PortalDuo is one patch, `portalduo.patch`, on top of a fixed Dolphin commit:

```
dolphin-emu/dolphin @ 5ebf34ea805068f7847869de8a4ff6f2522d95d6  (8 December 2026)
```

The patch touches Dolphin's Android app (`Source/Android`): the portal screen, the start
screen, and a few read-only JNI calls in `Source/Android/jni/SkylanderConfig.cpp`. Outside it,
only Dolphin's RetroAchievements client changes (`AchievementManager.cpp` and its CMake file), so
PortalDuo identifies itself as PortalDuo and stays in casual mode. How games are emulated is not
changed.

## You need

- Git
- JDK 21
- Android SDK with NDK `30.0.15729638` and CMake 3.25 or newer (Android Studio installs these
  when it opens the project, or use `sdkmanager`)

## Steps

```sh
git clone https://github.com/dolphin-emu/dolphin.git
cd dolphin
git checkout 5ebf34ea805068f7847869de8a4ff6f2522d95d6
git submodule update --init --recursive
git apply --whitespace=nowarn ../portalduo.patch

cd Source/Android
./gradlew assembleDebug          # Windows: gradlew.bat assembleDebug
```

The APK ends up in `Source/Android/app/build/outputs/apk/debug/`. Only arm64 is built.

A release build, signed with your own key:

```sh
./gradlew assembleRelease -Pkeystore=/path/to/key.jks -Pkeyalias=NAME -Pstorepass=PASS -Pkeypass=PASS
```

`git apply --check ../portalduo.patch` first tells you whether the patch fits; it only fits the
commit above.

## Notes

- Releases are release builds, package `io.github.spymanser.portalduo`, signed with the
  PortalDuo key. A debug build you make yourself is `io.github.spymanser.portalduo.debug` and
  installs next to it. An APK signed with any other key won't install over the official one:
  uninstall first (export your portal settings from Settings first if you want to keep them).
- Code for the portal is in
  `Source/Android/app/src/main/java/org/dolphinemu/dolphinemu/features/skylanders/ui/`.
  `SkylanderPortalPresentation.kt` is the bottom screen, `SkylanderImmersive.kt` the Immersive
  view, `PortalHome.kt` the start screen.
- Dolphin's own rules apply to anything sent back to Dolphin (see its `AGENTS.md` and
  `Contributing.md`). PortalDuo is not meant to be merged into Dolphin.
