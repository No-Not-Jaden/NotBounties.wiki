You can allow any item to be bountied on players by enabling the `bounty-items` feature in the money.yml file. Just set `mode` to ALLOW for the quick-setup, and you'll be able to bounty items with `/bounty (player) (material)`.
# Configuration Reference
```yaml
# these options control setting bounties with any item as currency - ex: placing an enchanted sword as a bounty
  bounty-items:
    # the status of this feature
    # ALLOW - items and the currency object can be used to set bounties
    # DENY - only the currency object can be used to set bounties
    # EXCLUSIVE - only items can be set as bounties and the currency object is only used for other features like immunity or auto bounties
    mode: DENY
    # The bounty-item-select GUI will be opened by default instead of the price-select if this is true
    default-gui: false
    # item values are used for tax and other features that use the total bounty
    # AUTO - Looks for a compatible plugin to get item values from, otherwise uses the item-values.yml file
    # FILE - Uses item values in the item-values.yml file
    # DISABLE - Items don't have monetary value
    # -=- PLUGINS -=-
    # ESSENTIALS
    # ECONOMY_SHOP_GUI
    #
    # you may want to override immunity if you disable this
    item-values: AUTO
    # Players can set item bounties on people with immunity
    # The value of the items may not be mapped to a currency value which doesn't work well if you want to add high valued items like Netherite to the bounty
    override-immunity: false
    # When the player buys their own bounty, they will get any items set on them
    # If this is false, the items will be sent back to the setter
    buy-items: true
    # Items from the player's inventory are tab completed when setting a bounty
    # This could cause some lag
    tab-complete: true
```
