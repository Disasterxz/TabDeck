<p align="center">
  <img src="docs/cover-en.png" alt="TabDeck: your tablet or phone turned into your PC's control panel" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Disasterxz/TabDeck/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/Disasterxz/TabDeck?label=Download&style=for-the-badge&color=4fd1c5"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-7%20%C2%B7%2010%20%C2%B7%2011-0b0c10?style=for-the-badge&logo=windows">
  <img alt="Android" src="https://img.shields.io/badge/Android-8%2B-0b0c10?style=for-the-badge&logo=android">
</p>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

# TabDeck

**TabDeck turns an Android tablet or phone into a control panel for your Windows PC.** Put it next to your keyboard to control music, volume and brightness, launch games and apps, fire Stream Deck–style shortcuts, watch your PC's performance in real time, and even use the tablet as a second monitor.

> The app's interface is in **Spanish**. This page explains it in English.

It comes in two parts that work together:

| Part | What it does |
|---|---|
| **TabDeck for Windows** (`TabDeck-Setup.exe`) | The PC program. It is the hub: it stores your settings, reads music, games and performance data, and has the window where you customize everything. |
| **TabDeck Android app** (`TabDeck.apk`) | The screen. It shows the panel full screen and sends your taps to the PC. The Windows installer puts it on your device over USB for you. |

> No account, subscription or internet connection needed. The tablet only talks to your PC, over USB or your Wi-Fi.

---

## Features

**Music**
- Control **any Windows media player**: Spotify, YouTube in the browser and most modern players. Play or pause, skip, seek, shuffle and repeat.
- Album art, title, artist and progress bar. If the player sends no artwork, TabDeck looks it up online (iTunes or Deezer).
- **Spotify queue**: see what's next and jump to any song. This needs your own free Spotify developer app, and picking songs needs Premium.

**Volume and brightness**
- PC volume in 1 % steps on the buttons and 5 % on the slider. 0 truly mutes.
- Screen brightness on laptops and supported monitors.
- **PC sound on the tablet**: choose where it plays (**PC**, **Tablet only** or **Both**). In *Tablet only* the PC goes silent and gets its volume back when you stop. It also works the other way: what plays on the tablet comes out of the PC speakers (Android 10 or later).

**Games**
- Games from **Steam, Epic Games, GOG Galaxy, Heroic, Xbox (XboxGames folder) and LaunchBox** in one place.
- Detects **emulators** (RetroArch, Dolphin, PCSX2, DuckStation, RPCS3, PPSSPP, Cemu, Ryujinx, Yuzu, Citra, melonDS, xemu, Xenia, MAME and more), the games in their playlists, and loose games in folders like `D:\Juegos` or `C:\Games`.
- **Your whole Steam library**: filter *Installed / Whole library*. Games you don't have installed are marked. Tap one and the tablet asks whether to install it, then shows progress, speed and time left. Other stores show installed games only.
- Per-game shortcut keys that also work in full-screen games, in-game chat typed on the tablet, plus Steam friends and chat with photos, links and game invites you can join on the PC.

**Stream Deck–style Deck**
- A button grid with tabs.
- Buttons open apps or websites, send key combos, control media and volume, or drive **OBS Studio** (record, stream, pause, replay buffer, virtual camera and more). OBS buttons only show while OBS is open.
- A **tools gallery** with 76 ready-made buttons (Windows shortcuts, apps, editing, browser, calls, Game Bar, Steam, NVIDIA, AMD, media and OBS).

**System**
- CPU, GPU, RAM, disk, network and ping with live charts.
- **Connected peripherals**: controllers with battery level, headsets, speakers, mics, keyboards and mice, USB drives, cameras and Bluetooth.
- Processes grouped by app. Long-press an app to bring it to the front, minimize, close, restart, pause, force-quit, open its file location or change its priority. Windows processes are protected.
- A dedicated **Peripherals** page, grouped by type, with battery, free space and connection type. It updates **instantly** when something is plugged in or removed. You can turn connect/disconnect alerts on or off. It warns about low battery, switches the PC's audio output and mic, ejects USB drives, tests controller rumble and keeps a history of what you plug in.

**No-PC mode (smart display)**
- The moment the PC turns off or disconnects, the tablet switches to a smart-display mode and hides everything that needs the PC. It goes back to TabDeck on its own when the PC returns.
- Clock in 9 styles (including analog and spelled out in words), date that opens a calendar with reminders, weather by hour or day.
- Music: control what plays in Spotify, YouTube Music, Apple Music, Amazon Music and more, or play the music stored on the tablet.
- Alarms with repeat days and 4 tones, plus a checklist.
- Full customization: 9 themes, accent color, gradient, solid, animated or **your own photo** backgrounds, fonts, card styles, a clock-only layout and scheduled night mode.

**Productivity**
- App launchers you add from the tablet (installed programs, Store apps or apps that are open; recently installed ones are marked as new), a PC file browser, calendar, notes and clipboard history. Images copied on the PC can be downloaded or copied to the tablet's clipboard (password-manager copies are ignored).
- Your AI coding agents while they work: sessions, last message, context use, activity and subagents. Optionally, answer Claude Code's permission prompts from the tablet.
- On-screen messages sent from the PC, with style, icon and sound.

**Always-on display (AOD)**
- 16 themes (including Pixel, Poster, Capsule and Edge light) and 9 effects; music capsule with a spinning disc, progress ring and controls; tablet battery at a glance.

**Full customization**
- Backgrounds: animated, patterns, gradients or your own photo.
- Clock styles, including flip cards, neon, analog and words.
- Progress bar and page indicator styles, cards, accent color, and which pages to show, in any order.
- A live preview on the PC shows every change.

See the screenshots in the [Spanish README](README.md#capturas).

---

## Install

**You need:** a Windows PC, an Android 8+ tablet or phone, and a USB cable that carries **data**.

1. Download `TabDeck-Setup-<version>.exe` from **[Releases](https://github.com/Disasterxz/TabDeck/releases/latest)** and run it. If SmartScreen appears, click **More info → Run anyway**; the installer isn't signed with a paid certificate.
2. The **setup wizard** opens and walks you through it:
   - Choose **tablet or phone**.
   - **Enable USB debugging**, with steps for Samsung, Xiaomi, Motorola/Pixel, Huawei/Honor and others: tap *Build number* 7 times, then turn on *USB debugging* in *Developer options*.
   - **Plug in the cable** and tap **Allow** on the device's "Allow USB debugging?" prompt.
   - The wizard **installs the app** on the device, **opens it**, grants its permissions and **pairs it** with your PC automatically.
   - The TabDeck window opens so you can start customizing.
3. From then on TabDeck **starts with Windows** and lives in the system tray. Closing the window doesn't stop it.

**Wi-Fi:** after setup, tap your **PC's name** on the tablet and choose Wi-Fi. Both devices must be on the same network.

---

## Tablet as a monitor
- **Mirror** your screen and control the PC by touch.
- **Extend**: Windows sees the tablet as a second display. This needs the free [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/latest), plus one click on *Prepare* in TabDeck's settings.
- Touch, **touchpad** or **keyboard** input, and quality presets from smooth to sharp.
- Needs **FFmpeg**: TabDeck **downloads it with one click** (about 100 MB, only once), from the PC settings or from the tablet. Requires Windows 8 or newer.

## Settings backup (`.tabdeck`)
- Saves everything in one `.tabdeck` file. **Double-click** it to restore, or open it on a new PC to move TabDeck there.
- Connected accounts (Steam, Spotify, the OBS password) are optional.
- An automatic backup is saved before every update and before every restore.

## Updates
**TabDeck updates itself, on the PC and on the tablet.**
- The Windows program checks for new releases at startup and every 6 hours.
- It downloads the new version, verifies its SHA-256, backs up your settings and installs silently, then restarts. It never does this while you are using monitor mode.
- Then it updates the tablet app too: by itself over USB, or with a single **Update** tap over Wi-Fi.
- Both must always be the same version. You can turn automatic updates off in *Settings → Updates*.

## Compatibility

| | Windows 10 / 11 (64-bit) | Windows 8.1 (64-bit) | Windows 7 SP1 (64-bit) |
|---|:-:|:-:|:-:|
| Program, panel, Deck, games, system, files | ✅ | ✅ | ✅ * |
| Music control for any player | ✅ | — | — |
| Monitor mode (mirror) | ✅ | ✅ | — |
| Monitor mode (extend) | ✅ | — | — |

\* Windows 7 needs Windows Management Framework 5.1. TabDeck is tested on Windows 10; Windows 7 and 8.1 haven't been tested on real hardware yet. 32-bit Windows isn't supported. Android 8.0+ is required; tested on a Samsung Galaxy Tab A11.

## Privacy
- Everything stays on your network: no TabDeck servers, accounts or analytics.
- Only album-art lookups (optional) and the Steam or Spotify connections you choose reach the internet.
- Settings open only on the PC itself, and devices need your approval or a PIN to pair.

## License
Free for personal use. **All rights reserved**: no selling, modified redistribution, decompiling or republishing. See [LICENSE](LICENSE). The source code is not published. TabDeck isn't affiliated with Valve, Spotify, Samsung, Google, Microsoft or the OBS Project.
