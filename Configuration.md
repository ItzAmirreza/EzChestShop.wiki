# Configuration
EzChestShop offers many options for customization with it's config.yml and Locale_XX.yml files. The focus of this page is on the config.yml file and how to configure it.

Unless explicitly mentioned below, all the settings in the configuration file can be reloaded using `/ecsadmin reload` while the server is running.

## Language
This defines the language file that will be used by default. See the Language Wiki for further Information.

## Holograms
You can toggle Hologram rendering entirely using `shops.hologram.show-holograms`. If set to false, shops will have no visual indications.

### Hologram Structure
The Layout of the Holograms can be completely customized and you can have different Structures for adminshops then for playershops. Each line of a Hologram is defined with a dash `- ` then the text follows.

If you think the texts and floating item(s) are too clustered together, you can change the line spacing of the elements through a multiplier: `shops.hologram.holo-line-spacing`. The default value is 1 = 100% line spacing. This value can be changed to e.g. 0.5 = 50% line spacing, or 2 = 200% line spacing, etc.
#### Special elements
* `<buy>..</buy>` ... HTML like tags, that are used for marking text as the buy price. When a Shop has disabled buy, everything between the tags (..) will be hidden.
* `<sell>..</sell>` ... HTML like tags, that are used for marking text as the sell price. When a Shop has disabled sell, everything between the tags (..) will be hidden.
* `<separator>..</separator>` ... HTML like tags, that are used for marking text as separators between buy and sell price. The contents of these tags (..) will only be shown if both buy and sell are enabled. If neither is enabled the disabled message of the Locale_XX.yml will be displayed.
* `[item]` ... This element will be replaced with a floating item, representing the item for sale. Any further content in this line is ignored.
#### Placeholders
* %currency% ... currency used by the server, defined under `shop.economy.currency`.
* %buy% ... buy price of the shop
* %maxbuy% ... maximum amount a player can buy of this shop, calculated via stock of the shop, balance of the player, as well as available inventory space.
* %sell% ... sell price of the shop
* %maxsell% ... maximum amount a player can sell to this shop, calculated via space in the shop, available items in the players inventory, as well as balance of the owner.
* %owner% ... name of the shops creator.

### Hologram display modes
There are two main modes for Hologram display:
* Distance based - Holograms are rendered at a certain distance and removed when leaving the range
* Eyeline based - Holograms are rendered when players look directly at the shop and removed after a certain delay

By default, the distance based mode is used, but since it's more performance intensive, it can be turned off via `shops.hologram.distance.toggled`. _Change requires Restart._
#### Distance based mode
* `shops.hologram.distance.range` allows users to define a Range at which Holograms should render in. Be careful with this option as this can spawn in a lot of Holograms simultaniously, depending on shop layouts. This might lag out players and potentially the server.
* `shops.hologram.distance.show-items-first` makes items render at the specified distance. Hologram texts will render only when looked at directly. This option is turned on by default.
#### Eyeline based mode
* `shops.hologram.hologram-disappearance-delay` is the delay (in seconds) after which a looked at Shop will disappear. Defaults to 10 seconds.
### Rotation
`shops.hologram.allow-rotation` by default this value is set to true. It allows users to rotate holograms around the chests. If set to false, players will not see the option to rotate holograms.

## Container
In this section, the type of applicable shop containers can be defined. Possible use cases for this are:
* Servers don't want their players to move shops around via Shulkerboxes.
* Big shopping areas can cause lag due to the holograms and chest tile entities. Therefore it might be a good idea to enable just Barrels because they are full blocks and therefore a bit less laggy.

The configurations are:
* `shop.containers.chests`
* `shop.containers.trapped-chests`
* `shop.containers.barrels`
* `shop.containers.shulkers`

## Number Format
The way numbers are formatted all over the plugin can be changed. Therefore, you can use this [number formatter](https://docs.oracle.com/en/java/javase/14/docs/api/java.base/java/text/DecimalFormat.html).
* GUI: `shop.display.number-format.gui`
* Chat: `shop.display.number-format.chat`
* Hologram: `shop.display.number-format.hologram`

## Shop Settings
### Defaults
You can change the default settings, including...
* if transaction messages should be sent `shop.settings.defaults.transaction-message`
* if buying is disabled `shop.settings.defaults.disable-buying`
* if selling is disabled `shop.settings.defaults.disable-selling`
* the default rotation `shop.settings.defaults.rotation`
* if Profits should be shared `shop.settings.defaults.share-profit`
### Shop creation
If `shop.settings.zero-price-equals-disabled` is set to true (default), a newly created shop with buy/sell price = 0 will set this option to disabled.

`shop.settings.buy-greater-than-sell` set to true (default) will require shops to have a buy price greater than the sell price. That way, players won't accidentally create a shop that is a permanent loss.
### Other
If `shop.settings.add-shulkershop-lore` is set to true (default), mined Shulkerbox shops will have a lore text, including details about the shop, like Item sold, Owner, etc (customizable via the translation files).

## Economy
Under `economy.server-currency`, you can define the currency that you are using for your server. Default = `$`

## Commands
If your server is not using the /shop or /adminshop command for anything else, you can enable aliases for the /ecs and /ecsadmin commands!
* `/ecs` works with `/shop` too if `commands.alias.ecs-shop` is set to true (default: false) _Change requires Restart._
* `/ecsadmin` works with `/adminshop` too if `commands.alias.ecsadmin-adminshop` is set to true (default: false) _Change requires Restart._

The `/checkprofits` command has a constant alias of `/cp`, but you can set how many purcheses/sales should be shown per page. (Default: 4)

## Permissions
If `permissions.create-shops` is set to true (default: false), players will require the permission `ecs.shops.limit.X` in order to create shops. `X` is the maximum amount of shops a player can create. If infinite at a certain rank, just set it to `999999` or any ridiculously high number.

## Tasks
The option `tasks.check-for-removed-shops` will enable a timed scanner that looks for broken shops, that are still saved, but actually do no longer exist. This might occur, when another plugin removes a chest shop. If the option is causing too much lag, set it to false (default: true). _Change requires Restart._

## Default configuration
```yml
# EzChestShop plugin configuration
# Before starting to config, please note that any usage of TABs in the config file may break the plugin so avoid using tabs and use space.
# If you need help/found a bug, please join our Discord: https://discord.gg/rSfsqgCqBZ
language: Locale_EN
shops:
  hologram:
   # holograms are all shown in the async way and they won't waste a single tick / nor they are buggy like some other plugins
    show-holograms: true
    # represents the holographic texts of chestshops. Use %item% to display the item's display name.
    # Use [item] for 1 Line to display the floating item. Use %buy% for buy price and %sell% for sell price.
    # %currency% is defined under economy.server-currency and %owner% represents the shops creator.
    # %maxbuy% & %maxsell% can be used to define the maximum amount a player can buy/sell to a shop at this time.
    # The HTML like <buy></buy> Syntax allows the plugin to remove parts of the message if buy/sell are disabled.
    holo-structure:
      - "<buy>&fBuy: &a%buy% %currency%</buy><separator> &f| </separator><sell>&fSell: &c%sell% %currency%</sell>"
      - "&d%item%"
      - "[item]"
    holo-structure-adminshop:
      - "<buy>&fBuy: &a%buy% %currency%</buy><separator> &f| </separator><sell>&fSell: &c%sell% %currency%</sell>"
      - "&d%item%"
      - "[item]"
    # Define a custom Line spacing multiplier. 1 is default.
    holo-line-spacing: 1
    # hologram will get removed after x seconds if plugin doesn't detect any movement toward chest shop (default: 10)
    hologram-disappearance-delay: 10
    # Allows players to rotate their Holograms to be displayed on different sides of the Block.
    allow-rotation: true
    # an alternative hologram display system, which is slower but provides easier visibility of nearby shops.
    distance:
      toggled: true
      # Defines the range at which shops will render holograms (default: 10.0)
      range: 10.0
      # Set if items should be rendered first and holograms only when looking at the shop directly.
      show-items-first: false
  # Define which containers are applicable for chest shops:
  container:
    chests: true
    trapped-chests: true
    barrels: true
    shulkers: true
  display:
   # define how the plugin should format displayed numbers, use: https://docs.oracle.com/en/java/javase/14/docs/api/java.base/java/text/DecimalFormat.html
    number-format:
      gui: "###,###.##"
      chat: "###,###.##"
      hologram: "###,###.##"
  settings:
   # Define the default settings when creating a shop:
    defaults:
      transaction-message: false
      disable-buying: false
      disable-selling: false
      rotation: "up"
      share-profit: true
    # If set to true, "/ecs create 12 0" will automatically disable selling(or buying if "/ecs create 0 12")
    zero-price-equals-disabled: true
    # If set to true, this setting will require players to use a buy price that is greater than the sell price.
    buy-greater-than-sell: true
    # If set to true Shulker shops will be given some Lore when mined (Set inside the language files)
    add-shulkershop-lore: true
economy:
 # Used to replace %currency% for the language files and the 2nd hologram line.
  server-currency: $
commands:
 # Register easier to remember alias on server startup: /shop and /adminshop
  alias:
    ecs-shop: false
    ecsadmin-adminshop: false
  checkprofit-lines-per-page: 4
permissions:
 # If set to true, players require the permission "ecs.shops.limit.X" where X is the maximum amount of shops a player can create.
  create-shops: false
tasks:
 # Normally, This option is for when server(basically other plugins) remove the chest shop, in this case, it could result in some issues
  # if this is causing so much lag, you can turn this off (requires restart)
  check-for-removed-shops: true
```