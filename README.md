# 🎵 Bindify

**Bindify** - лёгкое приложение для Windows, которое управляет Spotify глобальными горячими клавишами и кнопками мыши. 🎧 Переключайте треки, ставьте паузу и меняйте громкость, не открывая Spotify.

[![Русский](https://img.shields.io/badge/Русский-2ea44f?style=for-the-badge)](README.ru.md)
[![English](https://img.shields.io/badge/English-6e7781?style=for-the-badge)](README.en.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-6e7781?style=for-the-badge)](README.de.md)
[![Polski](https://img.shields.io/badge/Polski-6e7781?style=for-the-badge)](README.pl.md)
[![Українська](https://img.shields.io/badge/Українська-6e7781?style=for-the-badge)](README.uk.md)

<img width="1938" height="812" alt="image" src="https://github.com/user-attachments/assets/cd7e6b94-c267-4b5d-9993-eb476051f1a8" />

## 📥 Скачать

👉 [**Последняя версия**](https://github.com/K1FF1R41K/Bindify/releases/latest)

## ✨ Возможности

- ⌨️ **Глобальные горячие клавиши:** пауза/воспроизведение, следующий и предыдущий треки, громкость, отключение звука.
- 🖱️ **Бинды на кнопки мыши:** ЛКМ, ПКМ, СКМ, боковые кнопки и колесо - отдельно или с `Ctrl` / `Alt` / `Shift` / `Win`. Клики по окну Bindify и иконке в трее не перехватываются.
- 🔔 **Уведомления:** название, исполнитель и обложка трека; показ можно отключить галочкой в настройках.
- 🔊 **Громкость меняется внутри самого Spotify**, а не через микшер Windows. Для старых версий Spotify остаётся резерв через микшер (`pycaw`).
- 🎛️ **Два режима управления:** локальный и Spotify API (Premium) - подробнее ниже.
- 🟣 **Discord Rich Presence:** обложка, название, исполнитель и полоска времени; таймкод синхронизируется при перемотке, есть кнопка «Открыть в Spotify». Application ID уже встроен - нужен только запущенный Discord.
- ⚙️ **Удобные настройки:** отдельная страница настроек, автоподгонка высоты окна, RU/EN, настройка длительности уведомлений и шага громкости. `Esc` отменяет запись бинда, сообщение «Сохранено» исчезает через 5 секунд.
- 📌 **Системный трей и один экземпляр:** клик по иконке открывает страницу с биндами, повторный запуск не создаёт вторую копию.
- 🔄 **Автообновление:** тихая проверка при запуске и вручную, самообновление `.exe` с перезапуском и уведомлением в трее.

## 🕹️ Режимы работы

| | 🖥️ Локальный | ☁️ Spotify API (Premium) |
|---|:---:|:---:|
| Client ID | не нужен | нужен |
| Управление | окно Spotify | Spotify Web API |
| Обложки | могут показываться не всегда | всегда |
| Позиция трека | медиапанель Windows (SMTC) | Spotify API |
| Discord Rich Presence | да | да |

> 💡 Локальный режим не требует Premium: команды отправляются прямо в окно Spotify, громкость меняется через `spotify_cli.exe`. Режим Spotify API требует Premium и [Client ID](https://developer.spotify.com/dashboard) - он даёт стабильные обложки и точные данные о текущем треке.

## 🛠️ Используемые технологии

- 🐍 [Python](https://www.python.org/)
- 🪟 [PyQt6](https://pypi.org/project/PyQt6/)
- 🎧 [Spotipy](https://pypi.org/project/spotipy/)
- 🧩 [Windows API](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
- ⌨️ [Keyboard](https://pypi.org/project/keyboard/)
- 🔊 [Pycaw](https://pypi.org/project/pycaw/)
- 📊 [Psutil](https://pypi.org/project/psutil/)
- 🌐 [Requests](https://pypi.org/project/requests/)

## 👤 Автор

**K1FF1R41K** - [GitHub: K1FF1R41K/Bindify](https://github.com/K1FF1R41K/Bindify)
