Welcome to the NotBounties wiki!

# Installation
The plugin is ready to go out of the box! Just download the jar file from [Spigot](https://www.spigotmc.org/resources/notbounties.104484/) and drop it in your plugins folder. If you are using WorldGuard, you must restart your server for NotBounties to work correctly.
## Currency Setup
If you are using Vault, NotBounties will automatically hook into it, otherwise, the default currency is diamonds. If you want to use another currency, do `/bounty currency` in-game to set it up. For more information on a custom currency, see [Currency and Number Formatting](https://github.com/No-Not-Jaden/NotBounties/wiki/Currency-and-Number-Formatting).
## Customization
There are many features that can be customized to make your server stand out from the rest.
* Allow players to make [Bounty Posters](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Posters) or add a [Bounty Board](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Board) in a public area. The [poster style](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Posters#poster-style) can be customized too with a custom background and fonts.
* Change the [Wanted Tags](https://github.com/No-Not-Jaden/NotBounties/wiki/Wanted-Tags) text or minimum bounty. Your currency on your server may give people wanted tags too often or not at all.
* Have a Discord server for your Minecraft server? Set up a [Discord Webhook](https://github.com/No-Not-Jaden/NotBounties/wiki/Discord-Webhook).
* [Customize the GUI](https://github.com/No-Not-Jaden/NotBounties/wiki/Custom-GUI). The default GUI is purposely plain to allow you to give it a glow-up. If you have Geyser and Floodgate, you can customize a [Bedrock GUI](https://github.com/No-Not-Jaden/NotBounties/wiki/Custom-Bedrock-GUI).
* Most messages sent in chat can be changed in the [language.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/language.yml) file. GUI text can be changed in the [gui.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/gui.yml) file. Webhook messages can be changed in the [webhook.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/webhook.yml) file. Miscellaneous text, like wanted tags and bounty poster text can be changed in the [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml) file.
# Proxy Setup
1. Download the proxy version of NotBounties from [releases](https://github.com/No-Not-Jaden/NotBounties/releases). 
2. In each of your backend servers, enable the proxy in the [NotBounties/settings/databases.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/settings/databases.yml) file by setting `example-proxy.enabled` to true. If you do not want your data synced across servers, disable `database-sync`.
3. Reload the plugin with `/bounty reload`

***

# Additional Help & Troubleshooting
- View the [FAQ](https://github.com/No-Not-Jaden/NotBounties/wiki/FAQ) page.
- Join the [discord server](https://discord.gg/zEsUzwYEx7) for personalized help from the plugin creator himself! 