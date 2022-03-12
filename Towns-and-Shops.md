Shops, towns, and land are regions owned and controlled by players. Players can control various aspects of their region with commands. An admin is required to establish a region.

# Commands
### Player
* `/myland [subcommand (optional)]` and `/mytown [subcommand (optional)]`
  * **_No subcommand_** - Teleport to your region
  * `info` - Displays the region information
  * `help` - Displays subcommand options
  * `add [player name]` - Adds the target player name to your region
  * `remove [player name]` - Removes the target player name from your region 
  * `mobs [on/off]` - Control mob spawning in your region
  * `use [on/off]` - Control block/item usage in your region
  * `visitors [on/off]` - Control visitor access to your region
  * `splash [on/off]` - Control splash potion usage in your region
  * `leaves [on/off]` - Control leaf decay in your region
  * `vines [on/off]` - Control vine growth in your region
  * `weather [sun/storm/normal]` - Force a weather type in your region
  * `greeting [message]` - Set the region greeting message
  * `farewell [message]` - Set the region farewell message
* `/myshop [subcommand (optional)]`
  * **_No subcommand_** - Teleport to your shop
  * `open` - Allow entry into your shop region
  * `close` - Block entry into your shop region
  * `greeting [message]` - Set the shop region greeting message
  * `farewell [message]` - Set the shop region farewell message
### Admin
* `/land [subcommand]`, `/town [subcommand]`, and `/shop [subcommand]`
  * `list [category (optional)]` - List all player regions (or filter them by a category)
    * **This is not available for** `/shop`
  * `home [target player]` - Teleport to a player's region
  * `setup [target player]` - Creates region and configures initial flags
    * The region is a WorldGuard region, created from current WorldEdit selection
    * The region is named after the target player
      * Shops have _"shop"_ added to the end
    * The target player is the only member at first
  * `reset [target player]` - Resets region flags for the player's region to default
    * Also ensure that the player is a member of their own region
  * `give [target player]` - Give a player land/town region permissions
  * `take [target player]` - Removes a player's land/town region permissions
  * `sethome [target player]` - Sets the home block for a region
    * **This is not available for** `/shop`