**`config.yml`**
* **Economy**
    * [currency](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#currency)
    * [creationCost](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#creationCost)
    * [destructionCost](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#destructionCost)
    * [teleportCost](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#teleportCost)
    * [teleportCooldown](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#teleportCooldown)
    * [returnCreationCost](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#returnCreationCost)
    * [allowPartialSales](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#allowPartialSales)
    * [**Display**](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#Display)
    * [displayType](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#displayType)
    * [displayNameTags](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#currency)
    * [displayCycle](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#displayNameTags)
    * [forceDisplayToNoneIfBlocked](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#forceDisplayToNoneIfBlocked)
    * [displayLightLevel](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#displayLightLevel)
    * [setGlowingItemFrame](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#setGlowingItemFrame)
    * [setGlowingSignText](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#setGlowingSignText)
    * [priceSuffixes](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#priceSuffixes)
* **General**
    * [usePermissions](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#usePermissions)
    * [checkUpdates](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#checkUpdates)
    * [enableGUI](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#enableGUI)
    * [commandAlias](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#commandAlias)
    * [enabledContainers](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#enabledContainers)
    * [creationMethod](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#creationMethod)
    * [checkItemDurability](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#checkItemDurability)
    * [allowCreativeSelection](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#allowCreativeSelection)
    * [deletePlayerShopsAfterXHoursOffline](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#deletePlayerShopsAfterXHoursOffline)
    * [playSounds](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#playSounds)
    * [playEffects](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#playEffects)
    * [inverseComboShops](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#inverseComboShops)
    * [itemList](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#itemList)
    * [worldBlacklist](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#worldBlacklist)
    * [actionMappings](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#action-mappings)
    * [destroyShopRequiresSneak](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#destroyShopRequiresSneak)
* **Integrations**
    * [hookWorldGuard](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#Integrations)
    * [hookTowny](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#hookWorldGuard)
    * [dynmap-marker](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#dynmap-marker)
    * [bluemap-marker](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#bluemap-marker)
* **Shop Purchase Database Logging**
    * [logging](https://github.com/snowgears/shopbugs/wiki/Configuration-(config.yml)#logging)

# Economy Settings
## Currency
```yaml
currency:
  type: 'ITEM'
  name: 'Emerald(s)'
  format: '[price] [name]'
```
**type**

* `ITEM`: Shops will use a specified item as the currency (default is Emerald). To change this item in-game, hold the item you want to use as your currency in your hand, then run the command `/shop setcurrency`
* `VAULT`: Shops will use Vault as the currency/economy. This requires Vault to be installed on the server and will integrate with your existing economy plugin.
* `EXPERIENCE`: Shops will use experience points as the currency.

**name**

This is the name of the currency that shows up on signs. 
* If you are using `ITEM`, you will want to change this to the type of item being used. 
* If you are using `VAULT`, you will want to change this to a currency symbol like `$`. 
* If you are using `EXPERIENCE`, you will want to name this `Experience` or something similar.

**format**

This is the order in which prices are displayed. 
* For example, if you are using `ITEM` as the currency and `Emerald(s)` as the `name`, then using the format `[price] [name]` would show `5 Emerald(s)`. 
* If you are using `VAULT` and have your name set to `$`, this would by default show `5 $`, so you will need to change the format to something like `[name][price]` in order to show `$5`.

## creationCost
The amount of currency a player is charged to create a shop. By default there is no cost to create a shop, so if you would like to charge a fee, you can define it here.
```yaml
creationCost: 0
```

## destructionCost
The amount of currency a player is charged to destroy a shop. By default there is no cost to destroy a shop. If you would like to require players to pay a fee to destroy their shop, you can define it here.
```yaml
destructionCost: 0
```

## teleportCost
The amount of currency a player is charged to teleport to a shop (via the GUI)
```yaml
teleportCost: 0
```

## teleportCooldown
The amount of time (in seconds) a player must wait between shop teleports
```yaml
teleportCooldown: 0
```
## returnCreationCost
Should the player be refunded the creation cost when they destroy their own shop. By default players are not refunded their cost to create the shop. If you would like to refund players the creation cost, you can set this to true. This will either drop the item on the chest location if using `ITEM` currency, or deposit virtual funds if using `VAULT` currency.
```yaml
returnCreationCost: false
```

# General Settings

## Action Mappings
If you would like to change the way players interact with shops, you can modify the controls by changing the values inside of `actionMappings`.

```yaml
actionMappings:
  transactWithShop: 'RIGHT_CLICK_SIGN'
  transactWithShopFullStack: 'SHIFT_RIGHT_CLICK_SIGN'
  viewShopDetails: 'LEFT_CLICK_CHEST'
  cycleShopDisplay: 'SHIFT_RIGHT_CLICK_CHEST'
```
- `transactWithShop`: Buy/Sell an item
- `transactWithShopFullStack`: Purchase (or sell) 64 items from the shop (buy/sell a full stack)
- `viewShopDetails`: See the details about the shop owner, stock, and more in chat
- `cycleShopDisplay`: Cycle the "display" type that appears above the shop

If you would like to disable any of these actions, just set it to `NONE` and players will be unable to perform that action.

**Available Action Types**
```yaml
NONE # (disables the action)

LEFT_CLICK_SIGN
SHIFT_LEFT_CLICK_SIGN
RIGHT_CLICK_SIGN
SHIFT_RIGHT_CLICK_SIGN

LEFT_CLICK_CHEST
SHIFT_LEFT_CLICK_CHEST
RIGHT_CLICK_CHEST
SHIFT_RIGHT_CLICK_CHEST
```