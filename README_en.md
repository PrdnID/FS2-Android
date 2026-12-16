<div align="center">

[🇮🇩 Indonesia](README.md) · **🇬🇧 English**

# FIFA Street 2 for Android

**Unofficial Android port of FIFA Street 2 (Xbox, USA), built and optimized on the Pixel 7a (Mali-G710).**

Statically recompiled with [XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp) · Vulkan · arm64-v8a · SDL3

[![Latest release](https://img.shields.io/github/v/release/PrdnID/FS2-Android?label=release&style=flat-square)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PrdnID/FS2-Android/total?label=downloads&style=flat-square)](../../releases)
![visitors](https://visitor-badge.laobi.icu/badge?page_id=PrdnID.FS2-Android&left_text=visitors)
![Android 10+](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Vulkan 1.1](https://img.shields.io/badge/Vulkan-1.1-AC162C?style=flat-square&logo=vulkan&logoColor=white)

[![Support the Developer](https://img.shields.io/badge/Support_the_Developer-faae2b?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://saweria.co/PrdnID)

[**⬇ Download the latest APK**](../../releases/latest)

</div>

> [!IMPORTANT]
> This repo and its releases **do not include any game files**. You need your own **FIFA Street 2 (USA) (En, Es)** ISO.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="menu.jpg" alt="Main menu" width="100%"><br><sub>Main menu</sub></td>
    <td align="center"><img src="match.jpg" alt="Match" width="100%"><br><sub>Match</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="setting.jpg" alt="Game rules" width="100%"><br><sub>Game rules</sub></td>
    <td align="center"><img src="credit.jpg" alt="Game credits" width="100%"><br><sub>Game credits</sub></td>
  </tr>
</table>

## Tested devices

| Device | Processor | GPU | Resolution / Graphics | FPS |
|:---|:---|:---|:---:|:---:|
| **Google Pixel 7a**<br><sub>Main development device</sub> | Google Tensor G2 | Mali-G710 MP7 | 1080p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Smooth-2ea44f?style=flat-square) |
| **Samsung Galaxy A07** | MediaTek Helio G99 | Mali-G57 MC2 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Smooth-2ea44f?style=flat-square) |
| **Samsung Galaxy A06** | MediaTek Helio G85 | Mali-G52 MC2 | 720p · Original | ![60 FPS](https://img.shields.io/badge/60_FPS-Smooth-2ea44f?style=flat-square) |
| **Realme Note 60** | Unisoc T612 | Mali-G57 MP1 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Smooth-2ea44f?style=flat-square) |
| **Redmi 15C** | MediaTek Helio G81-Ultra | Mali-G52 MC2 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Smooth-2ea44f?style=flat-square) |

**FPS color legend:**
![Smooth](https://img.shields.io/badge/46%E2%80%9360_FPS-Smooth-2ea44f?style=flat-square)
![Playable](https://img.shields.io/badge/30%E2%80%9345_FPS-Playable-dbab09?style=flat-square)
![Not smooth](https://img.shields.io/badge/below_30_FPS-Not_smooth-d73a49?style=flat-square)

Other devices have not been tested yet. If you have tried it, please help add your device to this table:

[![Report a device test](https://img.shields.io/badge/Report_a_device_test-1f6feb?style=for-the-badge)](../../issues/new?template=laporan-uji-hp.yml)

The form asks for your phone model, processor, GPU, Android version, resolution, graphics quality, and the FPS you got. (The form is in Indonesian, but English answers are welcome.)

## Requirements

| | |
|---|---|
| Android | 10 (API 29) or newer |
| Processor | arm64-v8a (64-bit) |
| GPU | **Vulkan 1.1** support |
| Screen | Touch (landscape). Gamepad and keyboard optional |
| Storage | Free space equal to the ISO size, plus the ISO size again if you use the **Import game** button (the file is copied) |
| Permission | Access to all files (Android 11+) or storage permission (Android 10) |
| Game | **FIFA Street 2 (USA) (En, Es)** for Xbox, `default.xbe` SHA-1 `9c59ced6a2e361ba7130bb0dbfdb9106026574d5` |
| Internet | Only for update checks (optional) |

## Install

1. Download `FIFAStreet2-<version>.apk` from the [Releases](../../releases/latest) page, then install it (allow "install from this source" if asked).
2. Open the app and grant storage access.
3. Set up the game, choose one:
   - **Import game** in the first dialog: pick the ISO file and the app copies it to the game folder, or
   - copy the ISO to `/storage/emulated/0/PrdnID/FifaStreet2/` (or `PrdnID/FifaStreet2` on the SD card).
4. Start the game. On the title screen, tap the screen after **TAP TO PLAY** appears.

## Updating

Install the new APK **directly over** the old version, no uninstall needed. Settings and saves are kept. The app also checks for new releases when opened (and from the Settings menu) and shows the changelog.

Old builds signed with a different key must be uninstalled **once**. After that, all updates can be installed over the existing app.

## Controls and settings

- **Touch:** glass-style A, X, Y, B buttons, a left stick that auto-sprints when pushed far, a 4-direction SKILL slide button (D-pad + L), a replay button, and a D-pad in menus.
- **Gamepad and keyboard:** detected automatically through SDL.
- **Settings** (gear icon): graphics (quality, resolution, UI width, color style, FPS counter), sound, and touch.

## Known issues

- None found yet

Found a bug? Open an [Issue](../../issues) and include your phone model, Android version, app version, and steps to reproduce it.

## License and notes

GPL-3.0, see [LICENSE](LICENSE). Fan project, not affiliated with EA or Microsoft. FIFA Street is a trademark of its respective owner. No game files are distributed.

Port by **Prdn-ID**.

## Contact

[![Facebook](https://img.shields.io/badge/Facebook-Nanda_Yoga_Pradana-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/nandayogapradana.pradana)
[![Email](https://img.shields.io/badge/Email-Nandayogapradana%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Nandayogapradana@gmail.com)
