<p align="center"><img src="fastlane/metadata/android/en-US/images/icon.png" alt="Ondara" width="128" height="128"></p>

<h1 align="center">Ondara</h1>

<p align="center">
  Your YouTube Music on Android and Windows, without ads.<br>
  <a href="README.md">Castellano</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://github.com/Marietuno/Ondara/releases/latest/download/Ondara.apk"><b>⬇ Android (APK)</b></a> ·
  <a href="https://github.com/Marietuno/Ondara/releases/latest/download/Ondara-Desktop-Windows.zip"><b>⬇ Windows (ZIP)</b></a>
</p>

## What it does

- **Plays YouTube Music** with or without an account, including videos.
- **No ads.**
- **Lyrics** with translation and romanization.
- **Listen Together** with other people in real time.
- **Casting** to Google Cast, FCast, SONOS and DLNA devices.
- **Music recognition** through Shazam.
- **Imports** backups and playlists from other apps and services.
- **Discord, Last.fm and ListenBrainz.**
- **Customisable** player, backgrounds and fonts, with Material 3 Expressive design.
- **Updates from inside the app.**

## Install

**Android 7 or later**

1. Download [Ondara.apk](https://github.com/Marietuno/Ondara/releases/latest/download/Ondara.apk) and open it.
2. Allow installation from that app when Android asks.

**Windows 10 or 11, 64-bit**

1. Download [Ondara-Desktop-Windows.zip](https://github.com/Marietuno/Ondara/releases/latest/download/Ondara-Desktop-Windows.zip).
2. Extract the whole ZIP into a folder and open `Ondara.exe`.

More detailed guides: [Android](docs/install/android.md) and [Windows](docs/install/windows.md). Every version is in
[Releases](https://github.com/Marietuno/Ondara/releases).

> [!WARNING]
> Using Ondara to access YouTube Music may violate YouTube's Terms of Service. You use it at your own risk. YouTube Music is not available in
> every country.

## Found a bug or have an idea?

Open an [issue](https://github.com/Marietuno/Ondara/issues), in Spanish or English, with your version and what you were doing. Report vulnerabilities privately:
[SECURITY.md](SECURITY.md).

## Building

See [docs/development.md](docs/development.md).

```sh
git clone --recurse-submodules https://github.com/Marietuno/Ondara.git
cd Ondara
./gradlew :androidApp:assembleDebug
```

## Author and license

Creator: **Mario Miras** ([@Marietuno](https://github.com/Marietuno)). Licensed under the [GPL-3.0](LICENSE): you may use, change and share it as
long as you keep the author notices and publish your changes under the same license when you distribute them.

[Privacy policy](PRIVACY.md#ondara-privacy-policy)

<sub>Ondara is a modified version of Metrolist. Credits in [AUTHORS.md](AUTHORS.md). It is not affiliated with YouTube or Google LLC; trademarks
belong to their owners.</sub>
