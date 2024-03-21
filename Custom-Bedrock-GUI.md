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
The `player-text` option controls the text next to the player in GUIs that display players. The `set-whitelist` GUI will apply a ChatColor to the text depending if the player is whitelisted. This option is not required.
```yaml
  # text next to the player
  player-text: '&c&l{player}&8: &4{amount}'
```
## Player Button Commands & Max Players
The `player-button-commands` option allow you to run commands when a player button is clicked. This will only do anything in a simple form. This option is not required either way.
```yaml
  # these commands are activated when a player button is clicked
  player-button-commands:
    - '[p] bounty check {player}'
```
The `max-players` option controls the maximum number of players per page that will be displayed. Unlike the Java GUI, there aren't any slots to choose where the players are listed, so they are all listed together. This option is not required.
```yaml
  # max amount of players shown in one page
  max-players: 10
```
## Completion Commands
The `completion-commands` option will run a set of commands after the GUI is completed. If the form type is simple or modal, these commands are run when any button is clicked. If the form type is custom, these commands are run when the submit button is clicked. This is also where you handle the result of the custom form. To do that, there are a few placeholders that can be used.
```yaml
  completion-commands:
    - '[p] bounty {player1} {quantity}'
```
### Custom Form Placeholders
`{value}` looks for components in this order
* non-numerical input components with no commands
* step-slider components with no commands
* dropdown components with no commands
* non-numerical input components
* step-slider components
* dropdown components
`{quantity}` looks for components in this order
* numerical input components with no commands
* slider components with no commands
* numerical dropdown components with no commands
* numerical input components
* slider components
* numerical dropdown components
For more specific value gathering, `{value<x>}` can be used to get values from specific components. The <x> corresponds to the component order in the `components` list. Ex: consider the following configuration
```yaml
gui-type:
# other GUI settings...

# completion commands list
completion-commands:
  - 'say {value1} loves {value2}`
# components
components:
  1: person-input
  3: object-selector
```
The `person-input` and `object-selector` texts are references to custom components in the `custom-components` section. These could be any component except a button. `{value1}` corresponds to the `person-input` component and `{value2}` corresponds to the `object-selector` component. Note that the name of the options don't have to match the value number. The name of the options are for the order of their display; skipping numbers won't change their order. If the GUI user inputs "Lisa" for the first input, and selects "Cats" for the second input, the completion command will run `say Lisa loved Cats`.
### All Form Placeholders
* `{player<x>}` will be replaced with the name of the <x> player displayed in the GUI.
* [Action Command Placeholders](https://github.com/No-Not-Jaden/NotBounties/wiki/Action-Commands)
## Components
This is the most important setting in the GUI. It controls where the custom components are in the GUI and which form type will be used. If you want to learn about how to create your own custom component, scroll down a little bit to the custom components section.

Components will be positioned in numerical order - lower numbers will be at the top of the form, and higher numbers will be at the bottom of the form. It is good practice to keep your options in numerical order in the configuration when editing. If players will be displayed in a simple form, like with the set-whitelist GUI, the player buttons will be displayed at the 0 position, so in the set-whitelist example below, it will be between the back and next components.
```yaml
  # set-whitelist components
  components:
    -3: return-selection
    -2: add-offline
    -1: back
    1: next
```
# Custom Components

WIP