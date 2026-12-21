# TelegramBridge License

This license applies to the TelegramBridge plugin for Paper (Lite and Pro, including updates). Installing, running or using the plugin means you agree to these terms. If you don't agree, remove the plugin and don't use it.

## 1. Who I am and what this covers

I'm PROSTAK, the author of TelegramBridge. I issue Pro keys and provide support. My contact details, the price, what is included and how to pay are listed on the sales page (Boosty, Telegram, spigotmc.ru or another platform where you bought Pro).

I give Lite away for free. I provide Pro with a personal key after payment.

## 2. What you can do

- Use Lite on your Paper servers without a server limit.
- Share the original Lite jar unchanged with other server owners, as long as you don't charge for it.
- Use Pro on one server that the key was issued for (one key for one server ID).
- Make backups of your configs, logs and plugin folder.

## 3. What you can't do

- Publish, sell, share or resell a Pro key, or upload the Pro jar anywhere public.
- Use one Pro key on several servers, change the server ID, bypass the license check, or crack or modify the license code.
- Remove copyright and license notices from the jar or docs.
- Claim the plugin or any part of it as your own.

## 4. Key binding and reissue

A Pro key can be tied to a server ID. The ID is created on the first plugin start and stored in `plugins/TelegramBridge/state.yml` (`license-server-id`). You can see it with `/tg doctor`. If you do a clean install without `state.yml`, move to another server or change the ID, the key stops working. In that case, message me. I reissue the key for the new ID for the same period if the terms were not broken. I can refuse a reissue if the terms were violated.

When you move a key to another server, I can revoke the old key. If `license.revocations-url` is set in `config.yml`, the plugin downloads a signed revocation list and switches a revoked key to Lite. On servers that can't reach the revocation list, the old key works until its expiration date.

Old keys without server binding keep working if they were issued before binding was added.

## 5. Updates, support and changes

The scope of updates and support is listed on the sales page. I can release new versions and change what is included in Lite and Pro, as well as the required Paper and Java versions. For breaking updates I publish a changelog.

## 6. Refunds and payment

Payment, refunds and payment disputes are handled by the rules of the platform where you bought Pro and by the law of the Russian Federation. If the key doesn't work or the plugin is broken because of my mistake, message me. I will replace the key or refund you according to the platform's rules.

## 7. Third-party products

The plugin runs on Paper and can use Vault, LuckPerms, WorldGuard, WorldEdit, CoreProtect and PlaceholderAPI. Those products are not included. Their licenses and terms apply separately. Telegram requires your own bot token from @BotFather. CoreProtect must support your server version. For example, CoreProtect 25.0 does not start on Paper 26.4.1, so `/co` commands won't work there.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. The plugin is not affiliated with Mojang, Microsoft, PaperMC, Telegram or the authors of the plugins listed above.

## 8. Warranty and liability

The plugin is provided "as is". I don't guarantee that it will work without errors on every Paper build, third-party plugin or hosting provider. Back up your server data and plugin folder before updating. My liability is limited to the amount you paid for the Pro key in the last 12 months. I'm not liable for data loss, server downtime, Telegram blocks or actions of third-party plugins, unless the law says otherwise.

## 9. Termination

If you break these terms, your Pro license ends: the key is not renewed, and updates and support are not provided. You can keep using Lite under section 2.

## 10. Contact

Questions about the license, key reissue or refunds: use the contact on the sales page or in the message with your key.
