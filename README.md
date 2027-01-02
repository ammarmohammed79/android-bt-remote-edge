# Bluetooth HID Remote — Samsung Galaxy Edge Panel Edition

[![Stars](https://img.shields.io/github/stars/ammarmohammed79/android-bt-remote-edge?label=stars&logo=GitHub)](https://github.com/ammarmohammed79/android-bt-remote-edge)
[![Release](https://img.shields.io/github/v/release/ammarmohammed79/android-bt-remote-edge)](https://github.com/ammarmohammed79/android-bt-remote-edge/releases)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**BT Remote Edge** is a Samsung Galaxy **Edge Panel** fork of [jqssun/android-bt-remote](https://github.com/jqssun/android-bt-remote) (built on [Atharok/BtRemote](https://gitlab.com/Atharok/BtRemote)).

It turns your Samsung Galaxy phone into a native **Bluetooth Classic HID** keyboard, mouse, trackpad, and media remote that lives right alongside Samsung's built-in **Edge Panels** — with zero companion software required on your PC, Mac, iPad, iPhone, Linux, SteamOS, or Smart TV.

## Screenshots

| Remote Edge Panel | Mouse Edge Panel | Floating More Buttons | Floating Touchpad |
| :---: | :---: | :---: | :---: |
| ![Remote Edge Panel](https://raw.githubusercontent.com/ammarmohammed79/android-bt-remote-edge/main/screenshots/01-edge-remote-tab.jpg) | ![Mouse Edge Panel](https://raw.githubusercontent.com/ammarmohammed79/android-bt-remote-edge/main/screenshots/02-edge-mouse-tab.jpg) | ![Floating More Buttons](https://raw.githubusercontent.com/ammarmohammed79/android-bt-remote-edge/main/screenshots/03-floating-more-buttons.jpg) | ![Floating Touchpad](https://raw.githubusercontent.com/ammarmohammed79/android-bt-remote-edge/main/screenshots/04-floating-touchpad.jpg) |

## Highlights

- **Powered by Atharok/BtRemote 1.14.0** — includes latest mouse fixes, Show over Lock Screen setting, game controller navigation, and updated Android SDK support.
- **Native Samsung Galaxy Edge Panel (`CocktailBar` v2 / One UI)** — appears directly in **Settings → Display → Edge panels → Panels** with a crisp preview, `labelhide="true"`, and full edge-to-edge layout.
- **Independent Package ID (`io.github.jqssun.btremote.edge`)** — installs cleanly side-by-side with the original `Bluetooth Remote` app with no conflict.
- **Live Theme Sync** — automatically matches the app's Appearance settings (**System**, **Light**, **Dark**, **True Black OLED**, and **Android 12+ Dynamic Colors**).
- **3 Built-In Edge Panel Tabs**:
  - **Remote**: Media controls, D-Pad + OK (respects *Use Enter for selection*), Back/Home/Menu, Volume/Mute/Power, quick PC keys (`ESC`, `TAB`, `SPACE`, vector Backspace & Enter), plus **Keyboard** & **More** launchers.
  - **Mouse**: Step-cursor controls with adjustable speed, LMB/MID/RMB clicks, Scroll Up/Down, Page Up/Down, and a **Full Trackpad** launcher.
  - **Devices**: One-tap connect/disconnect for paired Bluetooth devices right from the Edge Panel.
- **Floating Overlays with Configurable Blur (0%–100%)**:
  - **Floating Keyboard** popup with direct text send and PC shortcut pills (`Ctrl+C/V/Z/A/W`, `Alt+Tab`, `Win`, `Win+D`, `F11`, `Esc`, `Tab`, `⌫`, `↵`).
  - **Floating Trackpad** popup (tap *Open Full Trackpad*) over your current screen without launching the full app.
  - **Floating More Buttons** overlay with TV (`CH-`, `CH+`) & PC quick shortcuts.
  - Adjustable **Background Blur (0%–100%)** slider & **Edge Panel Haptic Feedback** toggle in Settings.
- **Bilingual Support** — English and Arabic (`ar` / `ar-SA`) Edge Panel labels.

## Install

- **GitHub Releases**: Download the latest `BT-Remote-Edge-*.apk` from [Releases](https://github.com/ammarmohammed79/android-bt-remote-edge/releases/latest).
- **Komi Store**: Search for `android-bt-remote-edge` (or add `https://github.com/ammarmohammed79/android-bt-remote-edge`) in [Komi Store](https://komistore.app/) for one-tap installs and automatic updates.

### Enable on Samsung Galaxy

1. Install the APK and open **BT Remote Edge** once to grant Bluetooth permissions and pair your target device.
2. Go to **Settings → Display → Edge panels → Panels** (or tap **Open Edge Panel Settings** inside the app's Settings).
3. Enable **BT Remote / ريموت بلوتوث**.

## Building from Source

```shell
git submodule update --init --recursive
./build.sh
cd src
./gradlew assembleDefaultDebug
```

## Credits

- [jqssun/android-bt-remote](https://github.com/jqssun/android-bt-remote) for the cross-platform PC/macOS/iOS/Windows/Linux HID fork
- [Atharok/BtRemote](https://gitlab.com/Atharok/BtRemote) for the original BT Remote application
