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
obfs4 163.172.154.203:25557 83F05859D7504C147A15EA0C592FEC0CBD1B3CD9 cert=+uO/S2223y6HfK3UqYLRYcjWnRFpNdVVqk5Gy57JiZ+J16gCZfpkxznhYUuq8xiEhuFBbg
obfs4 185.177.207.10:56389 6B84EEA5CE85F8CA28102B0134851F0928921EC2 cert=p9L6+25s8bnfkye1ZxFeAE4mAGY7DH4Gaj7dxngIIzP9BtqrHHwZXdjMK0RVIQ34C7aqZw
```
📅 мосты tor актуальны на: 01.01.2027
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
