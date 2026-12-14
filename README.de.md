# 🎵 Bindify

**Bindify** ist eine leichte Windows-App, die Spotify über globale Hotkeys und Maustasten steuert. 🎧 Wechsle Titel, pausiere und ändere die Lautstärke, ohne Spotify zu öffnen – der aktuelle Titel wird in Benachrichtigungen und in deinem Discord-Profil angezeigt.

[![Русский](https://img.shields.io/badge/Русский-6e7781?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-2ea44f?style=for-the-badge)](README.en.md)
[![Polski](https://img.shields.io/badge/Polski-6e7781?style=for-the-badge)](README.pl.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-6e7781?style=for-the-badge)](README.de.md)
[![Українська](https://img.shields.io/badge/Українська-6e7781?style=for-the-badge)](README.uk.md)

<img width="1938" height="812" alt="image" src="https://github.com/user-attachments/assets/cd7e6b94-c267-4b5d-9993-eb476051f1a8" />

## 📥 Download

👉 [**Neueste Version**](https://github.com/K1FF1R41K/Bindify/releases/latest)

## ✨ Funktionen

- ⌨️ **Globale Hotkeys:** Play/Pause, nächster und vorheriger Titel, Lautstärke, Stummschaltung.
- 🖱️ **Maustasten-Bindings:** LMB, RMB, MMB, Seitentasten und Mausrad — einzeln oder mit `Ctrl` / `Alt` / `Shift` / `Win`. Klicks auf das Bindify-Fenster und das Tray-Symbol werden nicht abgefangen.
- 🔔 **Benachrichtigungen:** Titel, Interpret und Cover; kann in den Einstellungen per Checkbox deaktiviert werden.
- 🔊 **Die Lautstärke wird direkt in Spotify geändert**, nicht über den Windows-Mixer. Für ältere Spotify-Versionen gibt es einen Fallback über den Mixer (`pycaw`).
- 🎛️ **Zwei Steuerungsmodi:** lokal und Spotify API (Premium) — siehe unten.
- 🟣 **Discord Rich Presence:** Cover, Titel, Interpret und Fortschrittsbalken; der Zeitstempel synchronisiert sich beim Spulen, mit „In Spotify öffnen“-Button. Die Application ID ist bereits integriert — Discord muss nur laufen.
- ⚙️ **Praktische Einstellungen:** eigene Einstellungsseite, automatische Fensterhöhenanpassung, RU/EN, Einstellung der Benachrichtigungsdauer und Lautstärkeschrittweite. `Esc` bricht die Binding-Aufnahme ab, die Meldung „Gespeichert“ verschwindet nach 5 Sekunden.
- 📌 **System-Tray und Einzelinstanz:** Klick auf das Symbol öffnet die Bindings-Seite, ein erneuter Start erzeugt keine zweite Kopie.
- 🔄 **Auto-Update:** stille Prüfung beim Start und manuell, Selbstupdate der `.exe` mit Neustart und Tray-Benachrichtigung.

## 🕹️ Betriebsmodi

| | 🖥️ Lokal | ☁️ Spotify API (Premium) |
|---|:---:|:---:|
| Client ID | nicht erforderlich | erforderlich |
| Steuerung | Spotify-Fenster | Spotify Web API |
| Cover | werden nicht immer angezeigt | immer |
| Titelposition | Windows-Medienpanel (SMTC) | Spotify API |
| Discord Rich Presence | ja | ja |

> 💡 Der lokale Modus erfordert kein Premium: Befehle werden direkt an das Spotify-Fenster gesendet, die Lautstärke wird über `spotify_cli.exe` geändert. Der Spotify-API-Modus erfordert Premium und eine [Client ID](https://developer.spotify.com/dashboard) — er liefert stabile Cover und genaue Daten zum aktuellen Titel.

## 🛠️ Verwendete Technologien

- 🐍 [Python](https://www.python.org/)
- 🪟 [PyQt6](https://pypi.org/project/PyQt6/)
- 🎧 [Spotipy](https://pypi.org/project/spotipy/)
- 🧩 [Windows API](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
- ⌨️ [Keyboard](https://pypi.org/project/keyboard/)
- 🔊 [Pycaw](https://pypi.org/project/pycaw/)
- 📊 [Psutil](https://pypi.org/project/psutil/)
- 🌐 [Requests](https://pypi.org/project/requests/)

## 👤 Autor

**K1FF1R41K** — [GitHub: K1FF1R41K/Bindify](https://github.com/K1FF1R41K/Bindify)
