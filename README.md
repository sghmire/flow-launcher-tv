<div align="center">

# Flow Launcher

**An Apple TV-style home screen for Android TV and Google TV.**

Liquid Glass, spring animations, a Top Shelf, Control Center and an app switcher, in a small native APK with no third-party libraries.

[![Latest release](https://img.shields.io/github/v/release/sghmire/flow-launcher-tv?style=flat-square&label=latest&color=007AFF)](https://github.com/sghmire/flow-launcher-tv/releases/latest) [![Downloads](https://img.shields.io/github/downloads/sghmire/flow-launcher-tv/total?style=flat-square&color=34C759)](https://github.com/sghmire/flow-launcher-tv/releases) [![Free forever](https://img.shields.io/badge/price-free%20forever-34C759?style=flat-square)](#free-forever) [![Android TV 9+](https://img.shields.io/badge/Android%20TV%20%2F%20Google%20TV-9%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#installation)

[![Download APK](https://img.shields.io/badge/Download-Latest%20APK-007AFF?style=for-the-badge&logo=android&logoColor=white)](https://github.com/sghmire/flow-launcher-tv/releases/latest) [![Join the Beta](https://img.shields.io/badge/Join-the%20Beta-34C759?style=for-the-badge&logo=googleplay&logoColor=white)](#join-beta-testing)

![Flow home screen with Liquid Glass](docs/images/home-v011.webp)

[Features](#key-features) · [Screenshots](#screenshots) · [Install](#installation) · [Advanced mode](#advanced-mode-shizuku) · [Controls](#controls) · [Translate](#help-translate-flow) · [Feedback](#feature-requests)

</div>

> ## Free, forever
>
> **Flow is free to use, and it always will be.** If the day comes when I can't maintain Flow properly anymore, I'll release its source code as open source, so it can live on in the community's hands.

> ## Join Beta Testing
>
> Flow is coming to the Google Play Store, so anyone can install it from the store on their TV, with no APK to sideload, and get updates automatically.
>
> Before a new app can go public, Google asks for a Closed Test: at least 12 testers who stay opted in for 14 days. That's where you can help: join the group, opt in, then install Flow from Google Play on your TV and keep it installed for 14 days. You don't need to use it every day.
>
> The GitHub version isn't going anywhere. It stays here, free, with everything it has today, including [Advanced mode](#advanced-mode-shizuku).
>
> [![Join the testers group](https://img.shields.io/badge/1.%20Join-the%20testers%20group-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://groups.google.com/g/flowlauncher-testers) [![Opt in on Google Play](https://img.shields.io/badge/2.%20Opt%20in-on%20Google%20Play-34C759?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/apps/testing/com.gfs.flowlauncher)

## Thank You

Thank you to everyone who tests the betas, translates Flow into their language, reports bugs and shares ideas. Every issue and every message helps make Flow better.

## Key Features

- **tvOS-like Home** with a glass dock and a Top Shelf above it
- **Liquid Glass, Clear Glass or Matte**, each in Dark and Light
- **Top Shelf rows** of Continue Watching and picks from your apps
- **Featured and video wallpapers**, from your apps' art or your own photos and videos
- **Live wallpapers**: Live Earth, Aurora, Color Drift and your local weather
- **Up Next**, tonight's shows on one page: the last one you watched, Almost Done and New Episodes
- **Search** with keys on glass beside the results: apps, shows, movies and settings
- **Weather** in four layouts, with your own cities
- **Now Playing** with the app's queue, a Sleep Timer and lyrics
- **Flow Keyboard**, a full-screen tvOS-style keyboard
- **Recents** (double-press Home) and **Control Center** (hold Home)
- **Search** across apps, shows, and Google TV
- **Folders**, custom sorting, and app open and close animations
- **Weather on Home**, your local sky with moving rain, snow, clouds and stars
- **Aerials screen saver**, 19 videos of coasts, cities and Earth
- **Phone Mouse**, your phone as the TV's trackpad
- **Profiles, button mapping** and navigation sounds
- **TV settings in Flow's style**, with more in [Advanced mode](#advanced-mode-shizuku)

## Screenshots

| | |
| :---: | :---: |
| ![Apps without Top Shelf content fill the screen with their art](docs/images/home-stage-v011.webp) | ![The full app grid](docs/images/app-grid-v011.webp) |
| **Home:** an app's art fills the screen when it has no Top Shelf content | **App grid:** move down from the dock to see all your apps |
| ![Control Center](docs/images/control-center-v011.webp) | ![Search with Flow Keyboard](docs/images/search-keyboard-v011.webp) |
| **Control Center:** hold Home for power, network, audio, and more | **Search with Flow Keyboard:** results update as you type |
| ![Flow Settings](docs/images/settings-v011.webp) | ![Set Up Shizuku](docs/images/shizuku-setup-v011.webp) |
| **Settings:** Flow's and the TV's settings in one tvOS-style list | **Set Up Shizuku:** each step and its status, in order |

## Visual Demos

### Open an app

The focused tile grows to fill the screen and lands right in the app.

![Opening an app](docs/images/flow_opening.webp)

### Close an app

Press Home and the app shrinks back into its tile. The app keeps running.

![Closing an app](docs/images/flow_closing.webp)

### Switch apps with Recents

Double-press Home to fan out your recent apps, browse them, and jump straight back in.

![Switching apps in Recents](docs/images/flow_recents.webp)

## Installation

Requires **Android TV or Google TV on Android 9 or newer**.

1. Download the `.apk` from the [latest release](https://github.com/sghmire/flow-launcher-tv/releases/latest).
2. Copy it to your TV (with a USB drive or an app like **Send Files to TV**). Open it in a file manager, allow **Install unknown apps** if asked, then choose **Install**.
3. Open **Flow**. A short welcome guides you through setup:
   - **Show what's on:** allow TV listings for the Top Shelf and Continue Watching.
   - **Make Home open Flow:** on Google TV, turn on **Flow** in **Settings › Accessibility** so the Home button opens Flow. If Flow is greyed out there, open Flow's **App info**, choose **Allow restricted settings**, and try again.
   - **Shizuku** (optional): see [Advanced mode](#advanced-mode-shizuku) below. Choose **Not now** to skip it. Flow works fine without it.

To update, install the newer APK over the old one. Your layout and settings are kept. Flow can also check for updates in **Settings › System › Software Update**.

Prefer ADB?

```sh
adb connect TV_IP:PORT
adb install -r Flow-vX.Y.Z.apk
adb shell cmd package set-home-activity com.gfs.flow/.HomeActivity
```

## Advanced Mode (Shizuku)

[Shizuku](https://shizuku.rikka.app/) is a free helper app. While it runs, Flow can change things a normal app isn't allowed to, without a computer:

- Switch Wi‑Fi networks, change the resolution, and change the language
- Set the screen saver, its start time, and the sleep timer
- Pair Bluetooth remotes and headphones without extra prompts
- Map a remote button to **Send a key**
- Turn off Google TV's own Home so the Home button always opens Flow

You only need to set it up once. After that, **Flow starts Shizuku by itself, even after the TV restarts.** No computer is needed.

**Before you start:** the TV must be on **Wi‑Fi**, because Shizuku starts through Wireless debugging. A TV on Ethernet only can't use it.

### Setup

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

## Source Code & Collaboration

Flow's source is private for now, and signed APKs are published on [GitHub Releases](https://github.com/sghmire/flow-launcher-tv/releases). As promised [above](#free-forever), Flow stays free, and if it can no longer be maintained properly its source will be released as open source.

Want to collaborate? Android developers and designers are welcome, and access to the private source repository is available on request. Open a [GitHub Issue](https://github.com/sghmire/flow-launcher-tv/issues) or email **[contact@glideformstudio.com](mailto:contact@glideformstudio.com)**.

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
