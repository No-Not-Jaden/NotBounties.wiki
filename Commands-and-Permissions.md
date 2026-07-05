## Quick Setup
All players will have the required permissions by default. For most servers, all you need to do is give admins the `notbounties.admin` permission to manage other players' bounties.
## Default Permissions
By default, players will have the `notbounties.player` permission which grants the following children permissions:
- `notbounties.set`
- `notbounties.view`
- `notbounties.buyown`
- `notbounties.buyimmunity`
- `notbounties.removeimmunity`
- `notbounties.tracker`
- `notbounties.whitelist`
- `notbounties.basic`
- `notbounties.challenges`
- `notbounties.stats`
- `notbounties.claim`
- `notbounties.sort`
- `notbounties.gui`
- `notbounties.poster`
- `notbounties.hunt`

This should be everything the players need to use the plugin. *Note: Some of the permissions do not do anything unless their feature is enabled in the config*

## Commands and Their Permissions
You can view which commands you have access to with the `/bounty help` command. 

`(optional) <required>`
### notbounties.basic
Helpful commands for using the plugin.
- `/bounty help` - _Shows available commands._ 
- `/bounty bdc` - _Toggles the bounty broadcast message._ 
- `/bounty tutorial` - _Shows tutorial in chat._
### notbounties.view
Commands to view bounties.
- `/bounty check (player)` - _Checks a bounty._ 
- `/bounty list` - _Lists all bounties._ 
- `/bounty` - _Opens bounty GUI._ 
### notbounties.stats
Commands to view your own and other player stats.
- `/bounty top (all/kills/claimed/deaths/set/immunity/current) <list>` - _Lists the top 10 players with the respective stats._ 
- `/bounty stat (all/kills/claimed/deaths/set/immunity/current)` - _View your bounty stats._ 
### notbounties.set
Set a bounty.
- `/bounty (player) (amount)` - _Adds a bounty to a player._ 
- `/bounty set` - _Opens bounty-set GUI._ 
### notbounties.buyown
- `/bounty buy` - _Buy your own bounty._ 
### notbounties.buyimmunity
- `/bounty immunity (price)` - _Buy immunity to bounties under a certain price. Do not need (price) if permanent immunity is enabled._ 
### notbounties.removeimmunity
- `/bounty immunity remove` - _Removes purchased immunity from yourself._ 
### notbounties.hunt.start
- `/bounty hunt` - _Starts a bounty hunt with the GUI._ 
- `/bounty hunt (player) (time)` - _Starts a bounty hunt._ 
### notbounties.hunt.participate
- `/bounty hunt join (player)` - _Joins a bounty hunt._
- `/bounty hunt leave (player)` - _Leaves a bounty hunt._
- `/bounty hunt list` - _Lists active bounty hunts._
### notbounties.challenges
Commands to interact with bounty challenges. This feature must be enabled in the config. [More info](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Challenges)
- `/bounty challenges` - _Opens the challenges GUI._
- `/bounty challenges claim <challenge #>` - _Claim a challenge reward._
- `/bounty challenges check <challenge #>` - _Displays challenge info in chat._
### notbounties.whitelist
Commands to whitelist players to your set bounties. This feature must be enabled in the config. [More info](https://github.com/No-Not-Jaden/NotBounties/wiki/Bounty-Whitelists)
- `/bounty whitelist (add/remove/set) (whitelisted players)` - _Change the players that can claim the bounties you set._ 
- `/bounty whitelist <offline>` - _Opens the set whitelist GUI._ 
- `/bounty whitelist reset` - _Resets your whitelisted players._ 
- `/bounty whitelist view` - _Displays your whitelisted players in chat._ 
- `/bounty whitelist toggle` - _Toggles between whitelist and blacklist mode if enabled._
### notbounties.tracker.exempt
Exempt yourself from bounty tracking. This feature has to be enabled in the [display.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/settings/display.yml) file under the `tracking-exempt` section.
- `/bounty tracker exempt <enable/disable>`
### notbounties.sort
Sort the players in the GUI. You can leave out the number to toggle through the sort types. 0-3 for bounty-gui and 1-4 for the rest. (this will change in the future)
- `/bounty sort (gui-type) <#>`
### notbounties.admin
Commands to manage bounties.
- `/bounty immunity remove (player)` - _Removes purchased immunity from a player._ 
- `/bounty remove (player)` - _Removes all bounties from a player._ 
- `/bounty remove (player) from (setter)` - _Removes a specific bounty put on a player._ 
- `/bounty edit (player) (amount)` - _Edits a player's total bounty._ 
- `/bounty edit (player) from (setter) (amount)` - _Edits a specific bounty put on a player._ 
- `/bounty stat (all/kills/claimed/deaths/set/immunity/current) (player)` - _View a player's stats._
- `/bounty stat (all/kills/claimed/deaths/set/immunity/current) (player) edit (change)` - _Adds change to a player's stat. Can use negative numbers._
- `/bounty stat (all/kills/claimed/deaths/set/immunity/current) (player) setValue (new value)` - _Set a player's stat to a new value._
- `/bounty immunity give (player) (amount)` - _Give a player immunity._
- `/bounty tracker (player)` - _Gives you a compass that tracks a player with a bounty._ 
- `/bounty tracker (player) (receiver)` - _Gives receiver a compass that tracks a player with a bounty._ 
- `/bounty reload` - _Reloads the config files._ 
- `/bounty currency` - _Starts setup for the currency_ - 
- `/bounty poster (player)` (receiver) - _Gives receiver a poster of a player's bounty._ 
- `/bounty poster (player)` - _Gives you a poster of a player's bounty._ 
- `/bounty board <rank>` - _Creates a board for current bounties._ 
- `/bounty board clear` - _Removes every bounty board._ 
- `/bounty board remove` - _Removes a specific bounty board._ 
- `/bounty hunt cancel (player)` - _Ends a bounty hunt._ 
- `/bounty item (custom-item)` - _Give yourself a custom item from the GUI._
- `/bounty debug <enable/disable>` - _Returns information about the plugin._ 
- `/bountyadmin (player) <args>` - _Runs a bounty command for the player with admin permissions. <args> is the arguments for the command. e.g. /bountyadmin Not_Jaden immunity remove_ 
- `/bounty pause` - _Pauses the plugin's operation. No bounties can be set or claimed._
- `/bounty unpause` - _Unpauses the plugin's operation_
- `/bounty cleanEntities <radius>` - _Removes any nearby stuck bounty entities (like a floating wanted tag)_

## Other Permissions

- notbounties.immune - is immune from having bounties placed on them (default false)
- notbounties.immunity.murder - is immune from murder bounties (default false)
- notbounties.immunity.random - is immune from random bounties (default false)
- notbounties.immunity.timed - is immune from timed bounties (default false)
- notbounties.immunity.tracked - is immune from being tracked (default false)
- notbounties.tracker - allows players to use the bounty tracker (default true)
- notbounties.player - all of the basic player permissions (default true)
- notbounties.gui - use the GUI (default true)
- notbounties.claim - claim bounties

### Bounty Item Permissions
- notbounties.spawntracker - Allows the use of the admin command to spawn a tracker.
- notbounties.tracker.writeempty - Allows the player to write a bounty to an empty tracker using the admin command.
- notbounties.tracker.wash - Allows the player to throw a tracker in a filled cauldron to get an empty tracker.
- notbounties.tracker.craft - Allows the player to craft an empty tracker with a player head.
- notbounties.poster.tracking - Allows the player to click a poster with an empty tracker to track that bounty.
- notbounties.spawnposter - Allows the use of the admin command to spawn a poster.
- notbounties.poster.wash - Allows the player to throw a poster in a filled cauldron to get an empty map.
- notbounties.poster.craft - Allows the player to craft an empty map with a player head.
- notbounties.poster.write - Allows the player to write a bounty poster to an empty map using the admin command.

*Note: Immunity permissions must be enabled in the settings/immunity.yml file. If anyone has the `*` permission, they may become immune to bounties. [See here to fix](https://github.com/No-Not-Jaden/NotBounties/wiki/FAQ#how-do-i-make-operatorsadmins-not-immune-to-bounties)*