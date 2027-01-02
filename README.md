<h1><img src="assets/logo/logo.svg" width="48" align="absmiddle" alt=""> Stremio Enhanced Android</h1>

[![CI](https://github.com/t6fb3m59/stremio-enhanced-android/actions/workflows/ci.yml/badge.svg)](https://github.com/t6fb3m59/stremio-enhanced-android/actions/workflows/ci.yml)
[![License: AGPL v3+](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue.svg)](LICENSE)

> [!IMPORTANT]
> **This is not the official Stremio Enhanced.** It's a separate, unofficial Android port by [LogicalKarma](https://github.com/t6fb3m59). [Stremio Enhanced](https://github.com/REVENGE977/stremio-enhanced) for the desktop is made by [REVENGE977](https://github.com/REVENGE977). Please report problems with this app [here](https://github.com/t6fb3m59/stremio-enhanced-android/issues).

> [!NOTE]
> **Early versions (0.x).** Things may still change before 1.0. Each release lists its changes in the [changelog](CHANGELOG.md), and the app tells you about new ones. If something breaks or feels off, please [open an issue](https://github.com/t6fb3m59/stremio-enhanced-android/issues).

Stremio with plugins and themes, on your phone, tablet or TV.

![The player on a phone: large pause and skip buttons in the middle, the seek bar with the intro and the credits marked by a plugin, and Stremio's buttons along the bottom](docs/player.jpg)

![Three phone screens: the board, the installed plugins, and StremioSync's menu for watching together](docs/phone.png)

![The board on Android TV, with one title in focus](docs/tv.png)

It shows Stremio's own web app, runs Stremio Enhanced's own code inside it, and plays video with mpv. Plugins and themes made for the desktop work without changes, as long as they fit on a small screen.

## Features

- **Plugins and themes:** the same files as on desktop. Install them from the built-in marketplace or add your own from a file, turn plugins on and off without a restart, and change their settings. The app checks them for updates.
- **mpv for playback:** plays the formats Android's own player often can't, such as MKV with styled subtitles, using the hardware decoder when it can. Subtitles from addons and inside the video, audio tracks, speed and delay work from Stremio's player as usual.
- **Torrents work from the start:** the app downloads Stremio's streaming server when it first opens (about 5 MB), runs it on the device, where nothing else on your network can reach it, and keeps it up to date. Torrents show your IP address to everyone sharing them. Debrid and direct links don't need the server: you can turn it off in Settings, Streaming Server, or use one on your network.
- **A player for touch:** tap for the controls, double tap a side to skip, hold for double speed. Episodes, subtitles, speed and audio open as a sheet on the side. Films can also open in another player app.
- **Made for a phone:** landscape while playing, picture-in-picture with subtitles, headset and lock screen controls, sound in the background, the back button and gesture, and `stremio://` and magnet links. The film pauses when you unplug headphones or get a call, and goes on where it was when the connection comes back.
- **Android TV:** works with the remote or a game controller. The arrows move around, OK selects and Back closes what's open. In the player, OK pauses, Left and Right skip, and Up or Down opens the controls. See [Controllers](docs/controllers.md).
- **The newest Stremio, or an earlier one:** Stremio updates itself, and if an update breaks something you can pick an earlier version in the settings.
- **Your account, addons and library:** sign in as on any other device. Or use it as a guest.
- **Private by default:** no ads, no analytics, no server of our own. See [SECURITY.md](SECURITY.md) for what is sent where.

## Installation

You need Android 8.0 or newer, and an up-to-date Android System WebView (Android updates it by itself).

**With [Obtainium](https://obtainium.imranr.dev)**, which also keeps it up to date: add `https://github.com/t6fb3m59/stremio-enhanced-android` and turn on **Include prereleases**. [Step by step](docs/obtainium.md).

**By hand:**

1. Download the APK from the [releases page](https://github.com/t6fb3m59/stremio-enhanced-android/releases): `arm64-v8a` for almost every phone and tablet, `armeabi-v7a` for old 32-bit ones and many TVs, `x86_64` for emulators and Chromebooks with an Intel or AMD chip.
2. Open it. Android asks once whether your browser may install apps. For a TV, send the file over with an app for that, or use `adb install`.

It installs next to the official Stremio app. To update by hand, install the newer APK over it: your plugins and settings stay.

## Using it

1. Sign in to Stremio, or continue as a guest.
2. Plugins, themes and the marketplace are in Settings, under Stremio Enhanced. To use a plugin file you downloaded, go to Plugins and press **Add from a file**.
3. If you also have the official Stremio app, Android may open `stremio://` links there. To have addon installs and plugin sign-ins come back to this app, use **Open links in this app** in Settings, General.

## More to read

- [Troubleshooting](docs/troubleshooting.md): when something doesn't work.
- [Obtainium](docs/obtainium.md): installing and updating, step by step.
- [Controllers](docs/controllers.md): what the buttons do on a TV, a phone or a tablet.
- [How it works](docs/how-it-works.md): what runs where, and how the parts fit together.
- [Plugins and themes on Android](docs/plugins.md): for their authors.

## What's different from the desktop

These parts of Stremio Enhanced aren't in this app:

- **Upscaling shaders** such as Anime4K: small programs that the graphics chip runs on every frame to make a low-resolution video look sharper.
- **Smooth motion,** which blends frames together on fast screens.
- **Audio modes:** Night Mode makes loud scenes quieter and whispers louder, and Dialogue Boost lifts the voices.
- **Previews on the seek bar,** and the overlay with playback statistics.
- **Your own subtitle font,** and settings of your own in `mpv.conf`.
- **Its controller settings,** with buttons you can reassign. [Controllers](docs/controllers.md) work, with fixed buttons.
- **Discord activity.**

The app has its own updates instead of Stremio Enhanced's. There's no plugins folder to open: **Add from a file** takes its place.

## Building

You need Java 21, Node.js, and the Android SDK (platform 37.2, build tools, CMake and an NDK).

```sh
git clone --recurse-submodules https://github.com/t6fb3m59/stremio-enhanced-android
cd stremio-enhanced-android
(cd web && npm ci)
ANDROID_NDK_ROOT=/path/to/ndk ./gradlew :app:assembleDebug
```

The APKs are in `app/build/outputs/apk/debug/`. Add `-Pabis=arm64-v8a` to build only the one for your phone. Test builds install as their own app, next to a release.

## Credits

Built on [Stremio Enhanced](https://github.com/REVENGE977/stremio-enhanced) by REVENGE977. Video by [mpv](https://mpv.io) and [FFmpeg](https://ffmpeg.org), through [libmpv-android](https://github.com/jarnedemeulemeester/libmpv-android). See [NOTICE](NOTICE).

The film in the pictures is [Sintel](https://durian.blender.org), © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

Stremio is a trademark of its owners. This project isn't affiliated with them.

## License

[GNU AGPL v3 or later](LICENSE). Parts from other projects keep their own licenses; see [NOTICE](NOTICE).
