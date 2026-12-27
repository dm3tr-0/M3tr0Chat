<div align="center">

<img alt="aed45d8a-1488-41e0-9560-e678ac9894b5-4" src="https://github.com/user-attachments/assets/eb47f464-8846-4f3b-b304-79fb3579fefa" width="64" height="64">

# M3tr0Chat
[![GitHub license](https://img.shields.io/github/license/dm3tr-0/M3tr0Chat)](https://github.com/dm3tr-0/M3tr0Chat/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/dm3tr-0/M3tr0Chat)](https://github.com/dm3tr-0/M#tr0Chat/stargazers)

**Анонимный P2P мессенджер на python через Tor**

[Website](https://messenger.dm3tr0.ru/) · [Bridges](#tor-bridges) · [Download](#-installation)

</div>

---

M3tr0Chat — децентрализованный мессенджер с архитектурой «пользователь-пользователь» (P2P). Весь трафик маршрутизируется через сеть Tor, нет центральных серверов, переписки хранятся только локально.
> ⚠️ **Важно:** Это экспериментальный проект. Не используйте для передачи критически важных данных без аудита кода.

> ⚠️ **P.S.:** бинарники тора взяты с [официального сайта](https://www.torproject.org/download/tor/)

---

## Tor bridges
<!-- START_BRIDGES -->
```bash
obfs4 89.217.174.207:9001 B64C5A360D530633CB2D8DEC5D19CA35C4360C93 cert=aJecxsni6mgSTU0BPz3v0W7GA+RmjuDFA7NF+KffQNydMX7npDvjqrCXRnzY0ym9EKlLTw
obfs4 185.97.73.181:9025 B1623B3BC764CDEFAF2AB9FB0A5E924B1C3A9F09 cert=KqiDYliNX5Wd7dFzFrkaWEpI5he0YvP1myH9PDZEZB/muAe8de5wXXJIR6lGuopZpnIqKA
```
📅 мосты tor актуальны на: 27.12.2026
<!-- END_BRIDGES -->
---

## 🌐 Текущие возможности

<p>✅ Отправка текстовых сообщений через `.onion`-адреса  </p>
<p>✅ Автоматическое создание постоянного onion-сервиса при запуске  </p>
<p>✅ Работа через мосты Tor (obfs4) </p>
<p>✅ Кроссплатформенная основа (Windows/Linux/macOS)  </p>
<p>✅ web GUI-интерфейс </p>
<img width="1366" height="636" alt="551631252-f83a927c-3047-4374-a437-38ae0f13e25d" src="https://github.com/user-attachments/assets/7bbd93c3-9bd4-4e6a-bfec-9b277bfc8cdc" />

---

## ⚠️ Ограничения

<p>❌ Оба собеседника должны быть онлайн одновременно (иначе сообщения доходить не будут)</p>
<p>❌ Нет звонков и видеозвонков (низкая скорость Tor)</p>
<p>❌ Нет групповых чатов</p>
<p>❌ Первый запуск занимает несколько минут (инициализация Tor)</p>
<p>❌ При потере пароля восстановить переписки невозможно</p>


---

## 🚧 В разработке (планы)

| Фича | Статус |
|------|--------|
| 🔐 Сквозное шифрование | делаю сейчас |
| 💾 Локальное шифрование | Планируется |
| 👥 Система друзей / чёрный список | делаю сейчас |
| 🖼️ Отправка файлов (картинки/видео) | Планируется |
| 🔄 Автоматическое обновление | Планируется |
| ⚠️ Функции «защита от скриншотов» | Планируется |

---

## 🤝 Поддержка проекта

<p>⭐ Поставьте звезду на GitHub</p>
<p>🐞 Сообщайте об ошибках через Issues</p>
<p>💡 Предлагайте улучшения через Pull Requests или <a href="mailto:me@dm3tr0.ru">пишите на почту</a></p>
