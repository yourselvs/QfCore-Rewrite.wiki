Announcements are broadcast periodically to the whole server. These are loaded from the main config and are simple text broadcasts. Nothing interactive in them.

# Commands
* `/qann [announcement number]`
  * Manually send out an announcement by it's number in the announcement list

# Config files

### config.yml

Objects:
* announcement.interval
  * Number (in seconds) between announcements being broadcast
* announcement.messages
  * Simple list of strings that are announced
  * Compatible with chat colors
  * The order of the list determines the announcement number used in `/qann`