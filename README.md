<div align="center">

<img src="docs/images/flow-icon.png" alt="Flow icon" width="112">

# Flow Launcher

**An Apple TV-style home screen for Android TV and Google TV.**

[![Latest release](https://img.shields.io/github/v/release/sghmire/flow-launcher-tv?style=flat-square&label=latest&color=007AFF)](https://github.com/sghmire/flow-launcher-tv/releases/latest) [![Downloads](https://img.shields.io/github/downloads/sghmire/flow-launcher-tv/total?style=flat-square&color=34C759)](https://github.com/sghmire/flow-launcher-tv/releases) [![Free forever](https://img.shields.io/badge/price-free%20forever-34C759?style=flat-square)](#about-flow) [![Android TV 9+](https://img.shields.io/badge/Android%20TV%20%2F%20Google%20TV-9%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#install)

[![Get it on Google Play](https://img.shields.io/badge/Get%20it%20on-Google%20Play-01875F?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.gfs.flowlauncher) [![Download APK](https://img.shields.io/badge/Download-Latest%20APK-007AFF?style=for-the-badge&logo=android&logoColor=white)](https://github.com/sghmire/flow-launcher-tv/releases/latest)

![Top Shelf cards in two rows above the glass dock](docs/images/home-v040.webp)

[Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Controls](#controls) · [Advanced mode](#advanced-mode-shizuku) · [Translate](#help-translate-flow) · [Feedback](#feature-requests)

</div>

## Features

- **Top Shelf**: cards or posters from your apps, above a glass dock
- **Liquid Glass, Clear Glass or Matte**, in Dark and Light
- **Up Next**: what you're watching, almost done, and new episodes on one page
- **Weather and Now Playing** right on Home
- **Flow Wall and live wallpapers**: photos, videos, and the real sky over your city
- **Control Center, Recents and Search**, a button press away
- **Folders, profiles** and a Flow Apps Bar beside the clock
- **Aerials screen saver**: 19 videos of coasts, cities and Earth
- **Your phone as a trackpad**, button mapping and your own navigation sounds
- **Small and native**, with no third-party libraries

## Screenshots

| | |
| :---: | :---: |
| ![Weather on the Top Shelf](docs/images/weather-v040.webp) | ![Now Playing on the Top Shelf](docs/images/now-playing-v040.webp) |
| **Weather** | **Now Playing** |
| ![Up Next](docs/images/up-next-v040.webp) | ![Flow Wall](docs/images/flow-wall-v040.webp) |
| **Up Next** | **Flow Wall** |
| ![Files](docs/images/files-v040.webp) | ![Choosing Aerials](docs/images/aerials-v040.webp) |
| **Files** | **Aerials** |
| ![Search with Flow Keyboard](docs/images/search-keyboard-v011.webp) | ![Flow Settings](docs/images/settings-v011.webp) |
| **Search** | **Settings** |

## Install

Requires **Android TV or Google TV on Android 9 or newer**.

The easiest way is [Flow on Google Play](https://play.google.com/store/apps/details?id=com.gfs.flowlauncher). To install the APK instead:

1. Download the `.apk` from the [latest release](https://github.com/sghmire/flow-launcher-tv/releases/latest).
2. Copy it to your TV (with a USB drive or an app like **Send Files to TV**). Open it in a file manager, allow **Install unknown apps** if asked, then choose **Install**.
3. Open **Flow**. A short welcome guides you through setup:
   - **Show what's on:** allow TV listings for the Top Shelf and Continue Watching.
   - **Make Home open Flow:** on Google TV, turn on **Flow** in **Settings › Accessibility** so the Home button opens Flow. If Flow is greyed out there, open Flow's **App info**, choose **Allow restricted settings**, and try again.
   - **Shizuku** (optional): see [Advanced mode](#advanced-mode-shizuku) below. Choose **Not now** to skip it. Flow works fine without it.

To update, install the newer APK over the old one. Your layout and settings are kept. Flow can also check for updates in **Settings › System › Software Update**.

<details>
<summary>Install with ADB</summary>


```sh
adb connect TV_IP:PORT
adb install -r Flow-vX.Y.Z.apk
adb shell cmd package set-home-activity com.gfs.flow/.HomeActivity
```

</details>

## Controls

| Button | Action |
| --- | --- |
| **D-pad** | Move between apps and Top Shelf cards |
| **OK** | Open the focused app, card, or folder |
| **Hold OK** | App options: move, folders, change icon, app info |
| **Back** | Close menus and folders; return to the dock |
| **Home** | Return to Flow |
| **Double Home** | Open Recents (where the TV allows it) |
| **Hold Home** in an app | Open Control Center |
| **Up in Recents** | Dismiss an app |
| **Menu** | Flow Settings |

## Advanced Mode (Shizuku)

[Shizuku](https://shizuku.rikka.app/) is a free helper app. While it runs, Flow can change things a normal app isn't allowed to, without a computer:

- Switch Wi‑Fi networks, change the resolution, and change the language
- Set the screen saver, its start time, and the sleep timer
- Pair Bluetooth remotes and headphones without extra prompts
- Map a remote button to **Send a key**
- Turn off Google TV's own Home so the Home button always opens Flow

You only need to set it up once. After that, **Flow starts Shizuku by itself, even after the TV restarts.** No computer is needed.

**Before you start:** the TV must be on **Wi‑Fi**, because Shizuku starts through Wireless debugging. A TV on Ethernet only can't use it.

<details>
<summary>Setup, step by step</summary>

Open **Flow Settings** (press **Menu** on Home) › **Advanced Settings** › **Shizuku** › **Set up**. The page lists each step with its status, and the step you need next is highlighted. Do them in order:

<img src="docs/images/shizuku-setup-v011.webp" alt="Set Up Shizuku in Flow Settings" width="640">

| Step | What to do |
| --- | --- |
| **1. Get Shizuku** | Select **Get**. Flow downloads Shizuku from its official GitHub and checks its signature. Google Play says Shizuku isn't compatible with TVs, so Flow gets it for you. If asked, allow Flow to **install unknown apps**, select **Get** again, and confirm the install. |
| **2. Wi‑Fi** | Should say **Connected**. If not, connect in **Settings › Network**. |
| **3. Developer options** | Select **Turn on** to open **About**. Select **Android TV OS build** 7 times until it says you're a developer, then press Back. |
| **4. Wireless debugging** | Select **Turn on**, then in **Developer options › Debugging**, turn on **Wireless debugging** and press Back. |
| **5. Pair Flow** | Flow reads the pairing code from the screen, so first turn on **Flow** in **Accessibility** if it isn't on yet. Then select **Pair**. In **Wireless debugging**, choose **Pair device with pairing code**. Flow reads the code and pairs by itself, with no typing. |
| **6. Start Shizuku** | Select **Start**. When Shizuku asks, choose **Allow**. |
| **7. Unlock Flow's settings** | Select **Unlock**. Every setting in Flow now works. |

When every step shows a check, you're done. Flow keeps Shizuku running across restarts as long as Wi‑Fi and Wireless debugging stay on.

</details>

<details>
<summary>Troubleshooting</summary>

- **"Shizuku didn't start":** make sure the TV is on Wi‑Fi and Wireless debugging is still on, then select **Start** again.
- **Flow is greyed out in Accessibility:** open Flow's **App info**, choose **Allow restricted settings**, and try again.
- **Shizuku shows Allow instead of Running:** select it and choose **Allow** when Shizuku asks.
- **Changing Wi‑Fi networks stops Shizuku:** Flow warns you before switching. Start it again from **Advanced Settings** afterwards.

</details>

<details>
<summary>Have a computer? Unlock without Shizuku</summary>

The screen saver, timers, and Home button settings only need two one-time permissions, which ADB can grant:

```sh
adb shell pm grant com.gfs.flow android.permission.WRITE_SECURE_SETTINGS
adb shell appops set com.gfs.flow WRITE_SETTINGS allow
```

Wi‑Fi, resolution, language, and Send a key still need Shizuku.

</details>

## What Flow can't change

Flow is a launcher, and it runs without root. Even with [Advanced mode](#advanced-mode-shizuku), some things belong to Android and can't be changed by Flow:

- **Switching between Android users.** Android does the switch. The wait while it changes users, and the moments after while the new user starts, are Android's.
- **Android's own names and screens.** For example, the name Android gives a user, or Android's switching screen.
- **Other apps' content.** Rows like Continue Watching show what each app shares with the TV, when it shares it.

## Help Translate Flow

Flow can be translated into any language, and you don't need to be a developer to help.

1. Download [flow-strings.csv](translations/flow-strings.csv) (or your language's file from [translations](translations/), to improve one).
2. Fill in the translation column in Excel, Google Sheets or Numbers. Rows you leave empty stay in English.
3. Send it with the [Translation form](https://github.com/sghmire/flow-launcher-tv/issues/new?template=translation.yml).

Your language ships in the next update, under **Settings › General › Language**, and FlowTV follows it too. The [guide](translations/README.md) explains the notes column.

## Feature Requests

1. Requests are welcome, but they shouldn't change Flow's Apple TV-like look and experience.
2. Each request is checked so it won't noticeably slow the launcher down.
3. Please use the [issue forms](https://github.com/sghmire/flow-launcher-tv/issues/new/choose): one problem or idea per issue, tested on the latest release.

## About Flow

**Free, forever.** Flow is free, and that's not changing. I build it because I want a better TV home screen. If I ever have to step away, I'll put the code out there for anyone to pick up.

**Made from scratch.** Flow takes its look from Apple TV, but nothing in it comes from Apple. No icons, images, sounds, fonts or code have been copied from Apple's products. The look, the motion and the sounds are all recreated in Flow's own code. The few outside assets Flow ships with, such as its fonts, aerial footage and Earth maps, are openly licensed.

Flow is an independent project and isn't affiliated with or endorsed by Apple. Apple TV and tvOS are trademarks of Apple Inc.

**Source code.** Flow's source is private for now, and signed APKs are published on [GitHub Releases](https://github.com/sghmire/flow-launcher-tv/releases). As promised above, Flow stays free, and if it can no longer be maintained properly its source will be released as open source.

Want to collaborate? Android developers and designers are welcome, and access to the private source repository is available on request. Open a [GitHub Issue](https://github.com/sghmire/flow-launcher-tv/issues) or email **[contact@glideformstudio.com](mailto:contact@glideformstudio.com)**.

**Thank you** to everyone who tests the betas, translates Flow into their language, reports bugs and shares ideas. Every issue and every message helps make Flow better.
