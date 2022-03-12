# Commands
### Supplies commands
These commands give you items or grant you a temporary buff. Once one of these commands is used, a 24 hour cooldown is placed onto all 3 commands. These are hard-coded into the plugin.
* `/tools`
  * Gives the player a full set of iron tools, shears, and flint & steel
  * If the player has the permission `Qrpg.tools.2`, they get an extra Iron Pickaxe and a Coal Block
* `/supplies`
  * Gives the player two stacks of Cobblestone, two stacks of Stone, and a stack each of Oak and Birch Logs
  * If the player has the permission `Qrpg.supplies.2`, they get an extra 4 Glowstone

### Site commands
These commands go to specific [Sites](https://github.com/yourselvs/QfCore-Rewrite/wiki/Sites). These are hard-coded into the plugin.
* `/tlibrary`
  * Teleport to site `tlibrary`
* `/anvil [name (optional)]`
  * Teleport to site `tmanvil`
  * If a name is provided, the item the player is holding is renamed
    * Players who aren't admins can only rename weapons, armor, and tools
    * This requires the permission `QfCore.anvil.rename`
  * If a player has the `QfCore.admin` permission, they can use color codes.
* `/etable`
  * Teleport to site `tmenchant`

### Warcry command
* `/warcry [level 1-4 (optional)]`
  * **Level 1** - Gain Strength for 6 seconds, Hunger for 10
  * **Level 2** - Gain Strength for 10 seconds, Slowness for 2
  * **Level 2** - Gain Strength for 12 seconds, Slowness for 5
  * **Level 4** - Gain Strength for 16 seconds, Confusion for 9
  * Each level requires the necessary permission: `Qrpg.warcry.[level]`
  * If no level is provided, defaults to the highest level the player has permission for