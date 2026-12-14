# 🎵 Bindify

**Bindify** to lekkie narzędzie dla Windows, które kontroluje Spotify za pomocą globalnych skrótów klawiszowych i przycisków myszy. 🎧 Przełączaj utwory, pauzuj i zmieniaj głośność bez otwierania Spotify, a bieżący utwór wyświetla się w powiadomieniach i w Twoim profilu Discord.

[![Русский](https://img.shields.io/badge/Русский-6e7781?style=for-the-badge)](README.ru.md)
[![English](https://img.shields.io/badge/English-6e7781?style=for-the-badge)](README.en.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-6e7781?style=for-the-badge)](README.de.md)
[![Polski](https://img.shields.io/badge/Polski-2ea44f?style=for-the-badge)](README.pl.md)
[![Українська](https://img.shields.io/badge/Українська-6e7781?style=for-the-badge)](README.uk.md)

<img width="1938" height="812" alt="image" src="https://github.com/user-attachments/assets/cd7e6b94-c267-4b5d-9993-eb476051f1a8" />

## 📥 Pobierz

👉 [**Najnowsza wersja**](https://github.com/K1FF1R41K/Bindify/releases/latest)

## ✨ Funkcje

- ⌨️ **Globalne skróty:** odtwarzaj/pauzuj, następny i poprzedni utwór, głośność, wyciszenie.
- 🖱️ **Przypisania przycisków myszy:** LMB, RMB, MMB, przyciski boczne i kółko — osobno lub z `Ctrl` / `Alt` / `Shift` / `Win`. Kliknięcia w okno Bindify i ikonę w zasobniku nie są przechwytywane.
- 🔔 **Powiadomienia:** tytuł utworu, wykonawca i okładka; można je wyłączyć w ustawieniach.
- 🔊 **Głośność zmieniana jest wewnątrz samego Spotify**, a nie przez mikser Windows. Dla starszych wersji Spotify dostępny jest zapasowy sposób przez mikser (`pycaw`).
- 🎛️ **Dwa tryby sterowania:** lokalny i Spotify API (Premium) — szczegóły poniżej.
- 🟣 **Discord Rich Presence:** okładka, tytuł, wykonawca i pasek postępu; znacznik czasu synchronizuje się przy przewijaniu, jest przycisk „Otwórz w Spotify”. Application ID jest już wbudowane — wystarczy uruchomiony Discord.
- ⚙️ **Wygodne ustawienia:** osobna strona ustawień, automatyczne dopasowanie wysokości okna, RU/EN, regulacja czasu wyświetlania powiadomień i kroku głośności. `Esc` anuluje nagrywanie przypisania, a komunikat „Zapisano” znika po 5 sekundach.
- 📌 **Zasobnik systemowy i pojedyncza instancja:** kliknięcie ikony otwiera stronę przypisań, a ponowne uruchomienie nie tworzy drugiej kopii.
- 🔄 **Autoaktualizacja:** cicha kontrola przy starcie i ręczna, samodzielna aktualizacja `.exe` z restartem i powiadomieniem w zasobniku.

## 🕹️ Tryby pracy

| | 🖥️ Lokalny | ☁️ Spotify API (Premium) |
|---|:---:|:---:|
| Client ID | niewymagany | wymagany |
| Sterowanie | okno Spotify | Spotify Web API |
| Okładki | mogą nie zawsze się pokazywać | zawsze |
| Pozycja utworu | panel multimedialny Windows (SMTC) | Spotify API |
| Discord Rich Presence | tak | tak |

> 💡 Tryb lokalny nie wymaga Premium: polecenia są wysyłane bezpośrednio do okna Spotify, a głośność zmieniana przez `spotify_cli.exe`. Tryb Spotify API wymaga Premium i [Client ID](https://developer.spotify.com/dashboard) — zapewnia stabilne okładki i dokładne dane o bieżącym utworze.

## 🛠️ Użyte technologie

- 🐍 [Python](https://www.python.org/)
- 🪟 [PyQt6](https://pypi.org/project/PyQt6/)
- 🎧 [Spotipy](https://pypi.org/project/spotipy/)
- 🧩 [Windows API](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
- ⌨️ [Keyboard](https://pypi.org/project/keyboard/)
- 🔊 [Pycaw](https://pypi.org/project/pycaw/)
- 📊 [Psutil](https://pypi.org/project/psutil/)
- 🌐 [Requests](https://pypi.org/project/requests/)

## 👤 Autor

**K1FF1R41K** — [K1FF1R41K/Bindify](https://github.com/K1FF1R41K/Bindify)
