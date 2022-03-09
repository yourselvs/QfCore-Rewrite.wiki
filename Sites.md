Sites are places that a player can teleport to, similar to warps. They can be accessed by a variety of commands in other aspects of the QfCore plugin, or can be manually reached with the `/site` command, detailed below.

# Commands
* `/site`
  * List all available sites
* `/site list [category]`
  * List all sites whose category or subcategory match the provided argument
* `/site [site name]`
  * Teleport to the given site name if it exists
* `/setsite [site name] [category (optional)]`
  * Creates a site with the player's current location and passed in name and category
  * If no category is included, it defaults to `build`
  * The subcategory will always be `build`
* `/delsite [site name]`
  * Removes a site from the plugin by name

## Site-specific commands
Some commands go to specific sites. These are hard-coded into the plugin.
* `/tlibrary`
  * Teleport to site `tlibrary`
* `/anvil`
  * Teleport to site `tmanvil`
* `/etable`
  * Teleport to site `tmenchant`

# Config files

### config_sites.yml

Object structure: sites.[site name].[site property]
Site properties:
| **Property Name** | **Contents**                                   |
|-------------------|------------------------------------------------|
| name              | Text                                           |
| loc               | Text coordinates, "[X] [Y] [Z] [HORIZ] [VERT]" |
| category          | Text                                           |
| subcategory       | Text                                           |


