# GalaxyBudsClient for Android (standalone build)

This is the Android ARM64 build of [GalaxyBudsClient](https://github.com/timschneeb/GalaxyBudsClient) configured so the APK is self-contained and can be installed directly on a phone without Visual Studio / IDE deployment.

## Download & install

Grab `GalaxyBudsClient-android-arm64-full.apk` from the latest [Releases](https://github.com/JustSlowww/GalaxyBudsClient-Android/releases).

- **Requirements:** Android 7.0+ (API 24), arm64-v8a device.
- **Package ID:** `me.timschneeberger.galaxybudsclient` (full variant, built with `-p:NoDemo=true`; the older `v6.0.0-android.1` release contains the demo variant `me.timschneeberger.galaxybudsclient.demo`).
- **Install:** `adb install -r GalaxyBudsClient-android-arm64-full.apk`, or copy the APK to the phone and open it (allow install from unknown sources).
- **Permissions:** grant *Nearby devices* (`BLUETOOTH_CONNECT`) when prompted. On Android 11 and older the app also requests location for Bluetooth scanning. `INTERNET` is used for the app's optional crash reporting and links.
- **Close the official Galaxy Buds app first.** Only one app can hold the RFCOMM connection to the earbuds at a time.
- If the connection drops (e.g. earbuds idle or back in the case), open the app and tap **Connect** on the Home screen. RFCOMM errors such as `Broken pipe. Cancelled` in logcat are logged under the `GbClient` tag.

## What was broken

The earlier `v6.0.0-android` APK crashed immediately after launch with:

```
CLR error: Failed to load System.Private.CoreLib.dll
```

Cause: .NET Android **Fast Deployment** is enabled by default for Debug builds. It leaves managed assemblies out of the APK and relies on the IDE to push them to the device. Installing that APK manually therefore yields a package that cannot start.

Fix in `GalaxyBudsClient.Android/GalaxyBudsClient.Android.csproj`:

- `<EmbedAssembliesIntoApk>true</EmbedAssembliesIntoApk>` — every Debug and Release build now contains its own assemblies.
- `RuntimeIdentifiers` is now controlled by `-p:AndroidArm64Only=true`, which publishes only `android-arm64` without leaking the RID into referenced projects.
- Release builds use `AndroidLinkMode=Full` (full trimming), which cuts the arm64 APK from ~79 MB (SdkOnly) to ~51.5 MB.

## Build from source

Prerequisites:

- .NET SDK 11 with the Android workload: `dotnet workload install android`
- JDK 21 (set `JAVA_HOME` to it if needed)
- Android SDK with platform 37 / build-tools 37
- `adb` platform-tools (for installing)

From the repository root:

```sh
dotnet publish GalaxyBudsClient.Android/GalaxyBudsClient.Android.csproj \
  -f net11.0-android37.0 -c Release -m:1 \
  -p:NoDemo=true -p:AndroidArm64Only=true -p:AndroidPackageFormats=apk
```

On Windows, if the SDK/JDK are not in default locations, append:

```powershell
-p:AndroidSdkDirectory="$env:ANDROID_HOME" -p:JavaSdkDirectory="$env:JAVA_HOME"
```

Output:

```
GalaxyBudsClient.Android/bin/Release/net11.0-android37.0/publish/me.timschneeberger.galaxybudsclient-Signed.apk
```

Notes:

- Build with `-m:1` (single MSBuild node). Building all ABIs in parallel previously stalled during trimming on slower machines.
- Without `-p:AndroidArm64Only=true`, Release builds bundle `android-arm`, `android-arm64` and `android-x64` in one (much larger) APK.
- `-p:NoDemo=true` builds the full variant (`me.timschneeberger.galaxybudsclient`), which removes the demo restrictions (Rename, firmware flashing, usage reports, Hidden mode and multi-device support all work). Omit it to build the upstream demo variant (`me.timschneeberger.galaxybudsclient.demo`) where those items show the upstream "Not available in demo" dialog.
- Debug builds now also embed assemblies (self-contained APK), but are unlinked and much larger (~268 MB for arm64). Prefer `-c Release` for installation.
- The APK is signed with the auto-generated debug keystore (no `AndroidKeyStore` configured), which is fine for personal sideloading; it is not a Play Store upload key. The release on this repo was installed over the existing app with `adb install -r`.

## CI

`.github/workflows/android-arm64-release.yml` is a manual (`workflow_dispatch`) workflow that builds this repository's own source (full `NoDemo=true` variant) with the same `dotnet publish` command, verifies that the APK is large enough to contain the embedded assemblies, uploads it as a workflow artifact, and creates a GitHub release with the APK attached.

## Android limitations

The Android backend is a port of the desktop app; a few desktop-only integrations are disabled or hidden:

- Global hotkeys, media-key remote control, the notification listener and launch-on-boot/autostart are not implemented on Android (`AndroidPlatformImplCreator` returns `null` for those backends; `DesktopServices.IsAutoStartEnabled` is always `false`).
- Desktop-only settings and pages are hidden on Android (e.g. resume/pause playback sensor settings, Bixby remap, hotkey page, Battery history page).
- Some settings require the connected earbuds to support the feature (`RequiresFeatureBehavior`); items remain hidden until a supported device is connected.
- The released build is the full variant (`-p:NoDemo=true`), which unlocks Rename, firmware updates, usage reports, Hidden mode and multi-device support. Building without `NoDemo=true` produces the upstream demo variant, where those items are gated by the "Not available in demo" dialog.
- The UI is desktop-first: the breadcrumb/back header can overlap the page title on narrow mobile screens, and some labels are clipped.
- Earbud connection is a single RFCOMM session owned by this app; the official Galaxy Buds app must not be running/connected at the same time.

## Credits & license

- **Original project:** [GalaxyBudsClient](https://github.com/timschneeb/GalaxyBudsClient) by Tim Schneeberger ([@thepbone](https://github.com/thepbone) / [timschneeb](https://github.com/timschneeb)) and its contributors. The full contributor, translator, service and asset credits are in the root [README.md](../README.md#credits), including the Flaticon/Archival Android icon asset credit.
- **License:** GPLv3 - the full license text is in [LICENSE](../LICENSE). The app itself keeps the upstream GPLv3 notice during onboarding and in Settings (GPL-3.0 + link to the upstream repository), plus the "unofficial and not affiliated with Samsung" disclaimer.
- **Fork changes:** this repository is based on upstream commit `b5906c4f` and adds Android build/packaging changes on 2026-12-26 (see "What was broken" above, the docs and the CI workflow). The complete corresponding source for the released APKs is this repository at commit `bf8fa433`.
- **Build variants:** releases include the full variant built with `-p:NoDemo=true` (`me.timschneeberger.galaxybudsclient`) and an earlier demo release `v6.0.0-android.1` (`me.timschneeberger.galaxybudsclient.demo`). Both are unofficial personal builds of the GPLv3-licensed open-source app; GPLv3 permits charging for distribution and building the full variant from the public source.

## Verified on device

Tested on a Pixel 8 with Galaxy Buds2 using the 51.5 MB Release arm64 APK:

- Standalone install (`adb install -r`) and cold launch without IDE/adb deployment; app stays running with no crash.
- Demo variant (`me.timschneeberger.galaxybudsclient.demo`, `v6.0.0-android.1`): welcome/setup screens render and the full-trimmed Release build shows no missing views.
- Full variant (`me.timschneeberger.galaxybudsclient`, `-p:NoDemo=true`, `v6.0.0-android-full.1`): manifest reports the full package ID, `RequestFullVersion` is defined, and the app installs and cold-launches standalone with the process alive and `MainActivity` resumed (screen-level smoke tests were run on the identical shared UI code in the demo build).
- Connection to the bonded Galaxy Buds2 over the Android RFCOMM backend succeeds.
- Home screen shows live battery (80 % / 60 %), temperature and Wearing state read from the earbuds.
- Noise control, Touchpad, Advanced settings, Earbud fit test page and System pages open and render correctly on-device.