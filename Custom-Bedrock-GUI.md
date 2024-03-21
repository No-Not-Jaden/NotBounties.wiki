NotBounties provides the feature to use bedrock forms instead of the java chest interface. To use this feature, you must have GeyserMC and Floodgate installed on your server. You can download them [here](https://geysermc.org/download). The settings for this GUI can be found in the [bedrock-gui.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/bedrock-gui.yml) file.  <TODO: Insert example picture>
# Form Types
There are 3 different form types that can be displayed to a Bedrock player. The form that is used for each GUI is automatically selected depending on how many buttons there are.
## Simple Form (>2 Buttons)
The simple form has some text content at the top of the form and a list of buttons past that. If players are displayed, each player will have their own button with an image of their face on it.
## Modal Form (1-2 Buttons)
The modal form has a big box for text content and 2 buttons at the bottom. If players are displayed, they will be listed in the text content.
## Custom Form (0 Buttons)
The custom form has a lot of different components that can be used, but not buttons. The form is submitted through a button at the bottom. If players are displayed, they will be displayed as text labels.
# GUI Settings
Similarly to the Java GUI configuration, all of the GUI settings are past the `custom-components` section. The first GUI configuration listed is the `selection-gui`.
## Disabling
If you want your Bedrock users to always use the Java GUI, set the `enabled` option to false at the very top of the configuration. There is also the option to only disable specific Bedrock GUIs. This can be changed by setting the `enabled` option under a specific GUI configuration.
```yaml
# GUI to select different options
selection-gui:
  enabled: true
# other GUI options...
```
## GUI Name & Add Page
The `gui-name` option refers to the title of the GUI. The `add-page` option controls if the page number is added to the end of the name. The `add-page` option is not required. Alternatively, `{page}` and `{page_max}` can be used in the name to display the current page and maximum page.
```yaml
  # name of the gui
  gui-name: '&d&lBounties &9&lPage'
  # this will add the page number at the end of the gui name
  add-page: true
```
## Remove Page Items
The `remove-page-items` option controls if components with the `[next]` or `[back]` commands will be removed from the GUI if there is no next or previous page. This option is not required.
```yaml
  # this will remove items with actions of [next] or [back] if there is no next page or previous page
  remove-page-items: true
```
## Player Text
The `player-text` option controls the text next to the player in GUIs that display players. This option is not required.
```yaml
  # text next to the player
  player-text: '&c&l{player}&8: &4{amount}'
```
## Player Button Commands
The `player-button-commands` option allow you to run commands when a player button is clicked. This will only do anything in a simple form. This option is not required either way.
```yaml
  # these commands are activated when a player button is clicked
  player-button-commands:
    - '[p] bounty check {player}'
```

WIP