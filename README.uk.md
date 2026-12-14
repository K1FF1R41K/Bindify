# 🎵 Bindify

**Bindify** — легкий додаток для Windows, який керує Spotify за допомогою глобальних гарячих клавіш і кнопок миші. 🎧 Перемикайте треки, ставте паузу та змінюйте гучність, не відкриваючи Spotify, а поточний трек показується в сповіщеннях і у вашому профілі Discord.

[![Русский](https://img.shields.io/badge/Русский-6e7781?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-6e7781?style=for-the-badge)](README.en.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-6e7781?style=for-the-badge)](README.de.md)
[![Polski](https://img.shields.io/badge/Polski-6e7781?style=for-the-badge)](README.pl.md)
[![Українська](https://img.shields.io/badge/Українська-2ea44f?style=for-the-badge)](README.uk.md)

<img width="1938" height="812" alt="image" src="https://github.com/user-attachments/assets/cd7e6b94-c267-4b5d-9993-eb476051f1a8" />

## 📥 Завантажити

👉 [**Остання версія**](https://github.com/K1FF1R41K/Bindify/releases/latest)

## ✨ Можливості

- ⌨️ **Глобальні гарячі клавіші:** пауза/відтворення, наступний і попередній треки, гучність, вимкнення звуку.
- 🖱️ **Прив'язки до кнопок миші:** ЛКМ, ПКМ, СКМ, бічні кнопки та колесо — окремо або з `Ctrl` / `Alt` / `Shift` / `Win`. Кліки по вікну Bindify та іконці в треї не перехоплюються.
- 🔔 **Сповіщення:** назва, виконавець і обкладинка треку; показ можна вимкнути галочкою в налаштуваннях.
- 🔊 **Гучність змінюється всередині самого Spotify**, а не через мікшер Windows. Для старих версій Spotify залишається резерв через мікшер (`pycaw`).
- 🎛️ **Два режими керування:** локальний і Spotify API (Premium) — детальніше нижче.
- 🟣 **Discord Rich Presence:** обкладинка, назва, виконавець і смужка часу; таймкод синхронізується під час перемотування, є кнопка «Відкрити в Spotify». Application ID уже вбудовано — потрібен лише запущений Discord.
- ⚙️ **Зручні налаштування:** окрема сторінка налаштувань, автопідгонка висоти вікна, RU/EN, налаштування тривалості сповіщень і кроку гучності. `Esc` скасовує запис прив'язки, повідомлення «Збережено» зникає через 5 секунд.
- 📌 **Системний трей і один екземпляр:** клік по іконці відкриває сторінку з прив'язками, повторний запуск не створює другу копію.
- 🔄 **Автооновлення:** тиха перевірка під час запуску й вручну, самооновлення `.exe` з перезапуском і сповіщенням у треї.

## 🕹️ Режими роботи

| | 🖥️ Локальний | ☁️ Spotify API (Premium) |
|---|:---:|:---:|
| Client ID | не потрібен | потрібен |
| Керування | вікно Spotify | Spotify Web API |
| Обкладинки | можуть показуватися не завжди | завжди |
| Позиція треку | медіапанель Windows (SMTC) | Spotify API |
| Discord Rich Presence | так | так |

> 💡 Локальний режим не потребує Premium: команди надсилаються прямо у вікно Spotify, гучність змінюється через `spotify_cli.exe`. Режим Spotify API потребує Premium і [Client ID](https://developer.spotify.com/dashboard) — він дає стабільні обкладинки й точні дані про поточний трек.

## 🛠️ Використані технології

- 🐍 [Python](https://www.python.org/)
- 🪟 [PyQt6](https://pypi.org/project/PyQt6/)
- 🎧 [Spotipy](https://pypi.org/project/spotipy/)
- 🧩 [Windows API](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
- ⌨️ [Keyboard](https://pypi.org/project/keyboard/)
- 🔊 [Pycaw](https://pypi.org/project/pycaw/)
- 📊 [Psutil](https://pypi.org/project/psutil/)
- 🌐 [Requests](https://pypi.org/project/requests/)

## 👤 Автор

**K1FF1R41K** — [GitHub: K1FF1R41K/Bindify](https://github.com/K1FF1R41K/Bindify)
