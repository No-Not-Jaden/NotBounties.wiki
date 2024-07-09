
![Bounty Tracker Picture](https://github.com/No-Not-Jaden/NotBounties/assets/62413473/58caecab-7385-4b13-967d-e8950bf8505d)

The bounty tracker feature allows players to track players with bounties using a special compass. This compass will show the direction of the player with optional additional information like world, coordinates, or distance. By default, this is enabled, but only admins can obtain the compass. 
# Commands
* `/bounty tracker (player)` Gives you a compass that tracks a player with a bounty.
* `/bounty tracker (player) (receiver)` Gives receiver a compass that tracks a player with a bounty.
# Permission
Both commands require the `notbounties.admin` permission to run unless `give-own` is enabled, in which the first command will be able to be preformed by any player. To use the tracker, meaning the compass points to the active position of the player, the player must have the `notbounties.tracker` permission. Players have this permission by default.
# Configuration
All options for this feature are under the `bounty-tracker` configuration section. To disable this feature, set `enabled` to false.
## Give Own
The `give-own` option allows players to give themselves their own bounty tracker. They will be able to use the command `/bounty tracker (player)` to receive a free compass tracker. 
```yaml
  give-own: false
```
## Remove
The `remove` option decides how to remove old compasses that have already had their bounty claimed. 4 different settings for this correlate to numbers 0-3.
* [0] Don't ever remove compasses
* [1] Remove compasses if players hold them
* [2] Check inventories every 5 minutes
* [3] Check inventories every time a container is opened
The performance impact increases the higher the value is.
```yaml
  remove: 2
```
## Glow
The `glow` option controls how many blocks the player with the compass needs to be from the player with the bounty until a glow effect is added. Setting the value to 0 disables the glow. 
```yaml
  glow: 10
```
## Action Bar
The `action-bar` configuration section allows you to change what is displayed on the action bar when a player is holding a tracking compass. To disable the action bar from displaying, set `enabled` to false.
### Show Always
The `show-always` option controls whether the action bar is always displayed while the player is holding the compass or if it only displays when the player clicks.
```yaml
    show-always: true
```
### Player Name
`player-name` will show the player name of the person you are tracking in the action bar.
```yaml
    player-name: true
```
### Distance
`distance` will show the distance of the person you are tracking in the action bar.
```yaml
    distance: true
```
### Position
`position` will show the coordinates of the person you are tracking in the action bar.
```yaml
    position: false
```
## World
`world` will show the world of the person you are tracking in the action bar.
```yaml
    world: false
```
## Example
With every option enabled, the action bar would look something like: `Not_Jaden - 25m - 13x 63y 20z - world`

***

# Related Pages
* [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml)