# TelegramBridge

TelegramBridge is a Paper plugin that connects your Minecraft server to Telegram. It sends join, quit, death, chat and server start/stop messages to a chat or topic you choose, and lets you reply to game chat from Telegram. It also keeps an audit log of what happens on the server and shows it in a web viewer.

I made this plugin for my own server because checking the console from my phone was easier than keeping it open all day. I share the update files here.

## What is in this repository

This repository is used for plugin updates. It does not contain the source code.

- `latest.json` is the update manifest the plugin reads. It points to the right jar for each Paper version and includes SHA-256 hashes.
- [Releases](https://github.com/prostakish/telegrambridge-updates/releases) contains the jar files.
- [LICENSE.md](LICENSE.md) is the license for Lite and Pro.

The current version is 1.2.0. The plugin checks `latest.json` every 6 hours, downloads the jar for your server version and installs it after the next server restart. It never restarts the server by itself.

## What's new in 1.2.0

- Pro grief detector: alerts on series of rare ore mining or valuable items, with buttons to roll back CoreProtect for 5 minutes, freeze the player, open their inventory, kick or ban.
- Pro player dossier `/player`: first and last join, playtime, events, deaths and kills, builds and mining, suspicious actions, warnings, mutes and reports.
- Pro analytics `/analytics [days]`: a PNG activity chart, unique players, peak online, suspicious events and lag.
- PNG cards for join, quit and death with skin avatar, nick, online and reason. Pro can change the color, background and logo.
- Lite `/tg report PLAYER REASON` and `/tg admin REASON`.
- Public `/server` and `/info` commands.
- Pro automation schedules: at/every, online and TPS conditions, chat notifications and console commands.
- Pro web panel and Telegram Mini App: `/panel`, `/api/panel` and Telegram initData auth.
- Pro server network: hub and node, shared online `/online`, player search `/play` and cross-server chat.
- More resilient Telegram connection: reconnect delay up to 30 seconds, throttled duplicate errors, recovery notices and longer retries for queued messages.

## Download

Pick the jar that matches your Paper version.

| Paper | Java | File |
| --- | --- | --- |
| 1.20.1 to 1.20.6 | 17+ | `TelegramBridge-1.2.0-mc1.20.jar` |
| 1.21.x | 21+ | `TelegramBridge-1.2.0-mc1.21.jar` |
| 26.4+ | 25 | `TelegramBridge-1.2.0-mc26.jar` |

Go to [the latest release](https://github.com/prostakish/telegrambridge-updates/releases/latest) and download the file for your server.

The plugin is built for Paper. Spigot, Folia and other cores are not tested.

## Installation

1. Put the jar into the `plugins` folder.
2. Start the server once. Open `plugins/TelegramBridge/config.yml` and fill in `bot.token` and `chats.main.chat-id`.
3. Add the bot to your Telegram group. In @BotFather run `/setprivacy` and disable privacy mode, or make the bot an admin in the group. Send `/chatid` in the group and paste the number into `chats.main.chat-id`.
4. Run `/tg reload`, then `/tg doctor`. The doctor command shows if the bot connected, which chats are set up and if the license is valid.
5. Send a test message with `/tg test`.

If `api.telegram.org` is blocked on your server, set an HTTP or HTTPS proxy in `bot.proxy` or your own Bot API URL in `bot.api-url`. SOCKS proxies are not supported.

## Lite and Pro

The free Lite version includes:

- join, quit, death, chat and server start/stop notifications in the main chat;
- two-way chat between Minecraft and Telegram;
- basic audit log and web viewer with limits;
- `/status`, `/players`, `/tps`, `/logs` and `/say` in Telegram;
- `/tg report PLAYER REASON`, `/tg admin REASON`, `/server` and `/info`;
- admin commands like `/tg doctor`, `/tg reload`, `/tg status`, `/tg logs`, `/tg gui`, `/tg backup` and `/tg test`.

Pro unlocks all chats and custom formats, PlaceholderAPI, account linking, moderation from Telegram (kick, mute, ban, warnings), the full audit log with search and export, SQLite storage, alerts, subscriptions, automation rules, webhooks, incoming HTTP events, Discord notifications, multi-server support and integrations with Vault, LuckPerms, WorldGuard, CoreProtect and PlaceholderAPI.

Pro is tied to one server ID. You can find it in `/tg doctor`. To buy Pro or ask a question, message [@PROSTAKverify](https://t.me/PROSTAKverify) on Telegram or the bot [@bridgemostmc_bot](https://t.me/bridgemostmc_bot). Lite also shows a Pro link when someone tries a Pro feature.

## Useful commands

In game and in console (permission `telegrambridge.admin`):

- `/tg doctor` shows the configuration and server ID
- `/tg reload` reloads the config
- `/tg test` sends a test message
- `/tg update` checks for updates and `/tg rollback [version]` rolls back
- `/tgb` works as an alias if `/tg` is taken by another plugin

In Telegram:

- `/start`, `/menu`, `/help`, `/chatid`
- `/status`, `/players`, `/tps`, `/logs`, `/say`

## Links

- Modrinth: https://modrinth.com/plugin/telegrambridge-paper
- SpigotMC: https://www.spigotmc.org/resources/telegrambridge-telegram-notifications-chat-audit-log.141782/
- Hangar: https://hangar.papermc.io/PROSTAK/TelegramBridge
- Telegram support: [@PROSTAKverify](https://t.me/PROSTAKverify)

## License

TelegramBridge is under my own license. The full text is in [LICENSE.md](LICENSE.md). In short, Lite is free and can be shared unchanged for free, Pro keys are personal and tied to one server, and you can't resell the plugin or publish Pro jars.

Not affiliated with Mojang, Microsoft, PaperMC or Telegram.
