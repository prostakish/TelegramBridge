# TelegramBridge — Minecraft ↔ Telegram bridge plugin for Paper

[![Latest release](https://img.shields.io/github/v/release/prostakish/TelegramBridge?label=release)](https://github.com/prostakish/TelegramBridge/releases/latest)
[![Modrinth](https://img.shields.io/modrinth/v/telegrambridge-paper?label=modrinth&color=00af5c)](https://modrinth.com/plugin/telegrambridge-paper)
[![Hangar](https://img.shields.io/badge/Hangar-TelegramBridge-blue)](https://hangar.papermc.io/PROSTAK/TelegramBridge)

**TelegramBridge** is a Minecraft **Paper** plugin that connects a Minecraft server to **Telegram**: two-way chat, join/quit/death/server on-off notifications, account linking, 2FA / whitelist, moderation buttons right in Telegram, admin commands, alerts and an audit log.

**TelegramBridge** — это плагин-мост между сервером **Minecraft (Paper)** и **Telegram**: двусторонний чат, уведомления о входе/выходе/смерти/запуске сервера, привязка аккаунтов и 2FA, модерация (кик/мут/бан) кнопками в Telegram, админ-команды, алерты и журнал аудита. Бесплатная версия **Lite** и расширенная **Pro**.

> Русскоязычным администраторам: плагин для Minecraft, который отправляет события сервера в Telegram и позволяет отвечать в игровой чат прямо из Telegram. Работает на Paper 1.20.1–1.20.6, 1.21.x и 26.4+.

## Download / Скачать

Go to [**Releases**](https://github.com/prostakish/TelegramBridge/releases/latest) and download the jar for your Paper version / скачайте jar для своей версии Paper:

| Paper | Java | File |
| --- | --- | --- |
| 1.20.1 – 1.20.6 | 17+ | `TelegramBridge-<version>-mc1.20.jar` |
| 1.21.x | 21+ | `TelegramBridge-<version>-mc1.21.jar` |
| 26.4+ | 25 | `TelegramBridge-<version>-mc26.jar` |

Also available on:
[Modrinth](https://modrinth.com/plugin/telegrambridge-paper) ·
[Hangar](https://hangar.papermc.io/PROSTAK/TelegramBridge) ·
[SpigotMC](https://www.spigotmc.org/resources/telegrambridge-telegram-notifications-chat-audit-log.141782/)

## Features / Возможности

**Lite (free / бесплатно):**

- join, quit, death, chat and server start/stop notifications in the main Telegram chat;
- two-way chat between Minecraft and Telegram;
- basic audit log with a web viewer;
- `/status`, `/players`, `/tps`, `/logs`, `/say` from Telegram;
- `/tg report`, `/tg admin`, `/server`, `/info`;
- `/tg doctor`, `/tg reload`, `/tg test`, `/tg update`, `/tg rollback`, `/tg backup`, `/tg gui`.

**Pro:**

- all chats and topics, custom notification formats and PlaceholderAPI;
- Telegram account linking, 2FA, whitelist and login guard;
- moderation from Telegram: kick, mute, ban, warnings, player dossier `/player`;
- full audit log with search, filters, export, SQLite storage;
- alerts (grief detector, suspicious actions, TPS/lag), weekly report with PNG chart;
- automation schedules, webhooks, incoming HTTP events, polls and auto-moderation;
- multi-server network (hub/nodes, shared chat, global bans), Discord notifications;
- integrations: Vault, LuckPerms, WorldGuard, CoreProtect, PlaceholderAPI.

A single jar works as both Lite and Pro: without a key it runs as Lite; with a Pro key it unlocks everything. Подробное сравнение Lite и Pro — в документации релиза.

## Installation / Установка

1. Put the jar into the server's `plugins` folder. / Положите jar в папку `plugins`.
2. Start the server once, open `plugins/TelegramBridge/config.yml`, set `bot.token` and `chats.main.chat-id`.
3. Add the bot to your Telegram group. In `@BotFather` run `/setprivacy` and disable privacy mode (or make the bot a group admin). Send `/chatid` in the group and paste the number into `chats.main.chat-id`.
4. Run `/tg reload`, then `/tg doctor` to check the connection and see your server ID. Send a test message with `/tg test`.
5. Run `/tg reload` in console or in game after config changes.

If `api.telegram.org` is blocked on your server, set an HTTP/HTTPS proxy in `bot.proxy` or a custom Bot API URL in `bot.api-url`. SOCKS proxies are not supported directly.

## Useful commands / Команды

In game and console (permission `telegrambridge.admin`):

- `/tg doctor` — configuration check, connection status, server ID;
- `/tg reload`, `/tg test`, `/tg update`, `/tg rollback [version]`, `/tg backup`, `/tg gui`;
- `/tgb` — alias if `/tg` is already used by another plugin.

In Telegram: `/start`, `/menu`, `/help`, `/chatid`, `/status`, `/players`, `/tps`, `/logs`, `/say`.

## Lite and Pro / Lite и Pro

The free **Lite** version covers basic notifications, two-way main chat, basic audit log and core admin commands. **Pro** unlocks all chats and templates, account linking and 2FA, moderation, full audit log and export, alerts, automation, network features and integrations. Pro is tied to one server ID (shown by `/tg doctor`).

To buy Pro or ask a question / купить Pro или задать вопрос:

- Telegram: [@PROSTAKverify](https://t.me/PROSTAKverify)
- Order bot / бот-заказы: [@bridgemostmc_bot](https://t.me/bridgemostmc_bot)
- Modrinth: https://modrinth.com/plugin/telegrambridge-paper
- Hangar: https://hangar.papermc.io/PROSTAK/TelegramBridge

## About this repository / О репозитории

This repository hosts the plugin page, the **update manifest** (`latest.json`) and the **release jars** of TelegramBridge. It does not contain the source code.

- `latest.json` — update manifest read by the plugin: points to the jar for each Paper branch and includes SHA-256 hashes.
- [Releases](https://github.com/prostakish/TelegramBridge/releases) — jar files for Lite/Pro and release notes.
- [LICENSE.md](LICENSE.md) — license for Lite and Pro.

The plugin checks `latest.json` every 6 hours, downloads the jar for your server version and installs it after the next server restart. It never restarts the server by itself.

## License

TelegramBridge is under a custom license: the full text is in [LICENSE.md](LICENSE.md). In short, Lite is free and can be shared unchanged, Pro keys are personal and tied to one server, and reselling the plugin or publishing Pro jars is not allowed.

Not affiliated with Mojang, Microsoft, PaperMC or Telegram.
