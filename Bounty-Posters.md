Bounty posters are custom maps that show a player's skin and their bounty
![Example image of a bounty poster](https://i.imgur.com/IytLGx3.png)
# Usage
Admins can obtain bounty posters with the command `/bounty poster (player)` or `/bounty poster (player) (receiver)` to give someone else a poster. This will generate a map with the player's face on it and their bounty. 
# Customization
## Configuration
All of these settings are in the `bounty-poster` configuration section in [config.yml]().
### Let Players Have Access to the Poster Command
I don't recommend this on public servers because allowing players to get free items with only a command can get messy. The setting that controls this feature is `give-own`. By default it is false, but setting it to true will allow players to have access to the `/bounty poster (player)` command to give themselves a bounty poster. 
### Toggling the Bounty Reward
This is turned on by default, and bounty rewards will be displayed on the posters. This requires the maps to be updated every so often. The interval that the posters update can be changed in the []() section. To change this feature, change the `display-reward` option.  Disabling this feature can improve server performance but will change the location of the name to be centered. I suggest setting `clean-posters` to true. More information can be found in the [Clean Posters]() section.
### Displaying the Bounty Reward
The text for the bounty reward can be changed to whatever you would like. Placeholders and colors can even be used! This option is under the name of `reward-text`, and by default the text is `'REWARD: {reward}'`. This text is positioned directly below the player's name and is centered. Note: Keep this line as short as can be, especially if you aren't using [divisions](). The longer the text, the smaller it gets, and small text is hard to read on maps.
### Lock Maps
This will freeze the maps as soon as they are created. This can increase server performance. I suggest turning off `display-reward` to avoid confusion amongst your players.
```yaml
lock-maps: false
```
### Currency Wrapping
By default, this is set to false, and the prefix and suffix of the currency will not be shown on the map. Some currency characters, like the diamond used in the default suffix, will show as empty boxes on the map.
```yaml
currency-wrap: false
```


WIP