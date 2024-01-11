# Overview
The `bounty-claim-commands` config option is a useful tool to do a wide variety of actions after a bounty is claimed
# Placeholders
* `{player}` is replaced with the name of the player whose bounty was claimed and died
* `{killer}` is replaced with the name of the player who claimed the bounty
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders will be parsed if the plugin is enabled
# Command Sender
Starting the command with...
* [player] will run the command as the player whose bounty was claimed
* [killer] will run the command as the player who claimed the bounty
* neither will run the command from the console
Some special actions can occur as opposed to a command. To play a sound, use...
* `[sound_player] (SOUND_ID) <VOLUME> <PITCH>` to play a sound for the player
* `[sound_killer] (SOUND_ID) <VOLUME> <PITCH>` to play a sound for the killer
* `[sound] (SOUND_ID) <VOLUME> <PITCH>` to play a sound for everyone near the death
Sound IDs can be found on [this webpage](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html). Volume and pitch should stay at 1 for most cases. Another special action is `<respawn>`. Using this will respawn the player automatically.
```yaml
bounty-claim-commands:
  # this is the same as the command `execute at {killer} run minecraft:playsound minecraft:entity.ender_eye.death master @a ~ ~ ~ 1 1'
  - '[sound] ENTITY_ENDER_EYE_DEATH 1 1' 
  # this will respawn the player
  - '<respawn>'
  # this will open the bounty GUI for the player
  - '[player] bounty'
```
# Conditional Commands
Commands can check a couple of conditional values before executing. You can use none, one, or multiple in the same line.
* **Bounty Amount** - Starting a command with `>(amount)` or `<(amount)` will check if the claimed bounty is greater than or less than the value before executing.
* **Permission Nodes** - Starting a command with `@(player/killer)permission` or `!@(player/killer)permission` will check if the player or killer has or doesn't have a permission node before executing.
```yaml
bounty-claim-commands:
  # This tempbans the player if they had a bounty claimed greater than or equal to 2500 currency
  - '>(2499.99) tempban {player} 1h'
  # This will check if the killer has the permission node notbounties.view and will message the person they killed
  - '@(killer)notbounties.view [killer] msg {player} It wasn't personal.'
  # This will auto-respawn the player if the bounty is between 10 and 100, and they have the permission node plugin.quick-respawn
  - '>(10) <(100) @(player)plugin.quick-respawn <respawn>'
```

***

# Related Pages
## [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml)
## [Bounty Abuse Preventative Measures](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Abuse-Preventative-Measures)