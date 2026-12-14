# 🎵 Bindify

**Bindify** is a lightweight Windows app that controls Spotify with global hotkeys and mouse buttons. 🎧 Switch tracks, pause, and change volume without opening Spotify, while the current track is shown in notifications and on your Discord profile.

[![Русский](https://img.shields.io/badge/Русский-6e7781?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-2ea44f?style=for-the-badge)](README.en.md)
[![Polski](https://img.shields.io/badge/Polski-6e7781?style=for-the-badge)](README.pl.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-6e7781?style=for-the-badge)](README.de.md)
[![Українська](https://img.shields.io/badge/Українська-6e7781?style=for-the-badge)](README.uk.md)

<img width="1938" height="812" alt="image" src="https://github.com/user-attachments/assets/cd7e6b94-c267-4b5d-9993-eb476051f1a8" />

## 📥 Download

👉 [**Latest version**](https://github.com/K1FF1R41K/Bindify/releases/latest)

## ✨ Features

- ⌨️ **Global hotkeys:** play/pause, next and previous track, volume, mute.
- 🖱️ **Mouse button bindings:** LMB, RMB, MMB, side buttons and wheel — standalone or with `Ctrl` / `Alt` / `Shift` / `Win`. Clicks on the Bindify window and tray icon are not intercepted.
- 🔔 **Notifications:** track title, artist and cover art; can be disabled with a checkbox in settings.
- 🔊 **Volume is changed inside Spotify itself**, not via the Windows mixer. For older Spotify versions, a fallback via the mixer (`pycaw`) is available.
- 🎛️ **Two control modes:** local and Spotify API (Premium) — see below.
- 🟣 **Discord Rich Presence:** cover art, title, artist and progress bar; the timestamp syncs on seek, with an "Open in Spotify" button. The Application ID is already built in — just have Discord running.
- ⚙️ **Convenient settings:** dedicated settings page, automatic window height fitting, RU/EN, notification duration and volume step adjustment. `Esc` cancels binding recording, and the "Saved" message disappears after 5 seconds.
- 📌 **System tray and single instance:** clicking the icon opens the bindings page, and relaunching doesn't create a second copy.
- 🔄 **Auto-update:** silent check on startup and manually, self-updating the `.exe` with restart and a tray notification.

## 🕹️ Operating Modes

| | 🖥️ Local | ☁️ Spotify API (Premium) |
|---|:---:|:---:|
| Client ID | not required | required |
| Control | Spotify window | Spotify Web API |
| Cover art | may not always show | always |
| Track position | Windows media panel (SMTC) | Spotify API |
| Discord Rich Presence | yes | yes |

> 💡 The local mode doesn't require Premium: commands are sent directly to the Spotify window, and volume is changed via `spotify_cli.exe`. The Spotify API mode requires Premium and a [Client ID](https://developer.spotify.com/dashboard) — it provides stable cover art and accurate current track data.

## 🛠️ Technologies Used

- 🐍 [Python](https://www.python.org/)
- 🪟 [PyQt6](https://pypi.org/project/PyQt6/)
- 🎧 [Spotipy](https://pypi.org/project/spotipy/)
- 🧩 [Windows API](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
- ⌨️ [Keyboard](https://pypi.org/project/keyboard/)
- 🔊 [Pycaw](https://pypi.org/project/pycaw/)
- 📊 [Psutil](https://pypi.org/project/psutil/)
- 🌐 [Requests](https://pypi.org/project/requests/)

## 👤 Author

**K1FF1R41K** — [K1FF1R41K/Bindify](https://github.com/K1FF1R41K/Bindify)
