
![Wanted Tags Picture](https://github.com/No-Not-Jaden/NotBounties/assets/62413473/6ea5dcc4-c9c4-4ce6-806e-5fc51edd0596)

The wanted tags feature displays extra tags above a player's head when they reach a certain bounty. By default, this will display a player's bounty, but it can be changed to whatever you want.
# Placeholder
The placeholder `%notbounties_wanted%` will return the same text that is on the tag whether the feature is enabled or not. If you want to use an existing tags plugin, you can use this placeholder along with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).
# Configuration
All of the options to control this feature are in the [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml) file under the configuration section `wanted-tag`. To disable this feature, set `enabled` to false.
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

# Related Pages
* [config.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/config.yml)