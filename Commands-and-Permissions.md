- `/bounty help` - _Shows available commands._ notbounties.basic
- `/bounty bdc` - _Toggles the bounty broadcast message._ notbounties.basic
- `/bounty tutorial` - _Shows tutorial in chat._ notbounties.basic
- `/bounty check (player)` - _Checks a bounty._ notbounties.view
- `/bounty list` - _Lists all bounties._ notbounties.view
- `/bounty` - _Opens bounty GUI._ notbounties.view
- `/bounty top (all/kills/claimed/deaths/set/immunity/current) <list>` - _Lists the top 10 players with the respective stats._ notbounties.view
- `/bounty stat (all/kills/claimed/deaths/set/immunity/current)` - _View your bounty stats._ notbounties.view
- `/bounty (player) (amount)` - _Adds a bounty to a player._ notbounties.set
- `/bounty set` - _Opens bounty-set GUI._ notbounties.set
- `/bounty buy` - _Buy your own bounty._ notbounties.buyown
- `/bounty immunity (price)` - _Buy immunity to bounties under a certain price. Do not need (price) if permanent immunity is enabled._ notbounties.buyimmunity
- `/bounty immunity remove` - _Removes purchased immunity from yourself._ notbounties.removeimmunity
- `/bounty immunity remove (player)` - _Removes purchased immunity from a player._ notbounties.admin
- `/bounty remove (player)` - _Removes all bounties from a player._ notbounties.admin
- `/bounty remove (player) from (setter)` - _Removes a specific bounty put on a player._ notbounties.admin
- `/bounty edit (player) (amount)` - _Edits a player's total bounty._ notbounties.admin
- `/bounty edit (player) from (setter) (amount)` - _Edits a specific bounty put on a player._ notbounties.admin
- `/bounty tracker (player)` - _Gives you a compass that tracks a player with a bounty._ notbounties.admin
- `/bounty tracker (player) (receiver)` - _Gives receiver a compass that tracks a player with a bounty._ notbounties.admin
- `/bounty reload` - _Reloads the config files._ notbounties.admin
- `/bounty currency` - _Starts setup for the currency_ - notbounties.admin
- `/bounty whitelist (add/remove/set) (whitelisted players)` - _Change the players that can claim the bounties you set._ notbounties.whitelist
- `/bounty whitelist <offline>` - _Opens the set whitelist GUI._ notbounties.whitelist
- `/bounty whitelist reset` - _Resets your whitelisted players._ notbounties.whitelist
- `/bounty whitelist view` - _Displays your whitelisted players in chat._ notbounties.whitelist
- `/bounty poster (player)` - _Gives you a poster of a player's bounty._ notbounties.admin
- `/bounty poster (player)` (receiver) - _Gives receiver a poster of a player's bounty._ notbounties.admin
- `/bounty board <rank>` - _Creates a board for current bounties._ notbounties.admin
- `/bounty board clear` - _Removes every bounty board._ notbounties.admin
- `/bounty board remove` - _Removes a specific bounty board._ notbounties.admin
- `/bounty debug` - _Returns information about the plugin._ notbounties.admin

- `/bountyadmin (player) <args>` - _Runs a bounty command for the player with admin permissions. <args> is the arguments for the command. e.g. /bountyadmin Not_Jaden immunity remove_ notbounties.admin

notbounties.immune - is immune from having bounties placed on them
notbounties.tracker - allows players to use the bounty tracker (default true)
notbounties.player - all of the basic player permissions
notbounties.basic - use help, tutorial, and broadcast commands