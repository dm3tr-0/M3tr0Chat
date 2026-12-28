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
obfs4 100.8.170.63:50164 FBA329BA4F5FE648456C3A28BBAA3C7EBD118E08 cert=DKA6xS0N6c4I1CFVmWc/qgAEhPBgR/dPQyXhbkjt082Ka2xmq1pwSUpCPt626uuKW2Z1TA
obfs4 65.108.209.125:8080 96D8B85462218884AA561992B446ED201E33BCB7 cert=xndHHt72M61PCM+3G8vrhXd5tG0iJv2K7Dt79bQHmlbI4rVwQdU39PjSscmNq1j3AakOOQ
```
📅 мосты tor актуальны на: 28.12.2026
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
