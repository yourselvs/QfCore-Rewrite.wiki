# Commands
* `/go`
  * Opens an interface with various locations that the user can "go" to
  * Clicking on an option can run a specific command, go to a site, or force-warp a user

# Interfaces

![image](https://user-images.githubusercontent.com/14335486/157367997-8bbbef04-ba72-4fc7-be4e-ad1954900142.png)

Clickable objects appear at preset locations in the inventory. Various objects show up depending on the permissions you have, and other actions you can take on the server. For example, additional options show up if you have a town.

# Config files

**There are no config files. Each option is hard-coded into the plugin and cannot be configured without revising the plugin.** The method which creates these options is `QfMoveMgr.DoGo` on line 128. Click handling occurs in `QfMoveMgr.handleGoClick` on line 285.