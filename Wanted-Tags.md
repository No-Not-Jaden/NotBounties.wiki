
![Wanted Tags Picture](https://github.com/No-Not-Jaden/NotBounties/assets/62413473/6ea5dcc4-c9c4-4ce6-806e-5fc51edd0596)

The wanted tags feature displays extra tags above a player's head when they reach a certain bounty. By default, this will display a player's bounty, but it can be changed to whatever you want.
# Placeholder
The placeholder `%notbounties_wanted%` will return the same text that is on the tag whether the feature is enabled or not. If you want to use an existing tags plugin, you can use this placeholder along with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). If you want to setup wanted tags with the TAB plugin, then you will need to use this placeholder. See [Setup with TAB](https://github.com/No-Not-Jaden/NotBounties/wiki/Wanted-Tags/#setup-with-tab).
# Configuration
All of the options to control this feature are in the [settings/display.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/settings/display.yml) file under the configuration section `wanted-tag`. To disable this feature, set `enabled` to false.
## Offset
The `offset` option controls how far the tag is above the player's head. It is measured in blocks. If you have other tags, you can change this offset to be above them.
```yaml
 offset: 0.4
```
## Text
The `text` option controls what is displayed in the wanted tag. {level} will be replaced with the level text which can be read about [below](https://github.com/No-Not-Jaden/NotBounties/wiki/Wanted-Tags#level), and {amount} will be replaced with the bounty amount. PlaceholderAPI placeholders are welcome here too. 
```yaml
  text: '&f{level}&6&lWANTED&f: {amount}'
```
## Minimum Bounty
The `min-bounty` option controls the threshold that bounties need to cross for a player to have a wanted tag.
```yaml
  min-bounty: 100
```
## Hide When Sneaking
The `hide-when-sneaking` option controls whether the wanted tag is removed when a player is sneaking. With this disabled, players won't be able to hide without their wanted tag showing.
```yaml
  hide-when-sneaking: true
```
### Hide When Moving
The `hide-when-moving` option controls whether the wanted tag is removed when a player is moving. Sometimes there is desync from the tag position and the player when they are moving. It's up to your preferences whether you are ok with that or not.
```yaml
  hide-when-moving: false
```
### Text Update Interval
The `text-update-interval` option controls the time between updates for the text in milliseconds. The text only updates when the configuration is changed or the player's bounty is changed, so this doesn't need to be a low number.
```yaml
  text-update-interval: 2000
```
### Visibility Update Interval
The `visibility-update-interval` option controls the time between updates for the visibility in milliseconds. The visibility will change if the player goes invisible or hides the tag with one of the above options. 
```yaml
  visibility-update-interval: 150
```
### Show Own
The `show-own` option controls whether you can see your own wanted tag or not. Your own tag will look like it lags behind you when you move.
```yaml
show-own: false
```
## Level
The `level` section allows you to add different text depending on how high the bounty is. You must include {level} in the `text` for this to show up. You can add as many levels as you want; follow the pattern with `(amount):'(text)'`. You cannot use decimal values here. In the default configuration shown below, bounties below 1000 and above the `min-bounty` option will have no level text. Bounties equal to or above 1000 will have one skull. Bounties equal to or above 2500 will have two skulls, and so on.
```yaml
  level:
    # minimum bounty amount: text
    1000: '&f☠ '
    2500: '&c☠☠ '
    5000: '&4☠☠☠ '
```
***

# Setup with [TAB](https://www.spigotmc.org/resources/tab-1-5-1-21-4.57806/)
If you don't want to use NotBounties' methods of displaying this tag, you can use the placeholder with a nametag plugin like TAB. This section will walk you through setting up the wanted tag to be displayed with the TAB plugin. This only works for Minecraft versions 1.20.3 and greater. If you want to use an earlier version, you must install an earlier version of TAB before [unlimited name tags were removed](https://gist.github.com/NEZNAMY/f4cabf2fd9251a836b5eb877720dee5c), and use the placeholder with that feature.
1. Disable wanted tags in the NotBounties config. Under the `wanted-tag` configuration section, set the `enabled` option to false.
2. Install [TAB](https://www.spigotmc.org/resources/tab-1-5-1-21-4.57806/) and [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
3. Restart your server to load the new plugins.
4. In TAB's config.yml, find the `belowname-objective` section. Set `enabled` to true, `fancy-value` to %notbounties_wanted%, and `title` to ''.
```yaml
belowname-objective:
  enabled: true
  disable-condition: '%world%=disabledworld'
  fancy-value-default: NPC
  fancy-value: '%notbounties_wanted%'
  value: '%health%'
  title: ''
```
There is more information about this TAB feature [here](https://github.com/NEZNAMY/TAB/wiki/Feature-guide:-Belowname).

5. Reload TAB with `/tab reload`

You should now see the wanted tag below player's names. If you don't see it, they may not have a bounty over the [min-bounty](https://github.com/No-Not-Jaden/NotBounties/wiki/Wanted-Tags/#minimum-bounty). I recommend playing around with the TAB configuration to get it looking how you want it to.

# Related Pages
* [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml)