## Info
An app to easily display statistics on the scoreboard.
## How to install
Make sure you have **a recent Carpet Mod version installed (1.4.44 or higher)** before installing.
* `/carpet scriptsAppStore CommandLeo/scarpet/contents/programs`: this will tell Carpet where to find the script. 
* `/script download stat.sc`: this will download the script. It **will give you an error** (`Error when handling of setting up... for custom type misc_stat`) but it's nothing to worry about.
* `/script load stat`: this will reload the script.
## Commands

## Changelog

### V2
* Completely rewrote almost all the code from scratch in order to improve performance and eliminate bugs.
* Added new dig types. The available ones now are: `combined_blocks` (default; sum of all blocks mined), `total` (sum of all tool uses) and types for each kind of tool (`pick`, `pickshovel`, `shovel`, `axe`, `hoe`). Unlike `total`, `combined_blocks` counts blocks you destroyed by hand and can't be cheated by punching entities with a tool. The default dig type can be changed with `/stat settings default_dig`.
* Statistics for whitelisted offline players are now available for all dig categories (can be disabled with `/stat settings offline_digs`).
* A convenient dig display is now visible in the tablist (it won't interfere with carpet mod loggers). It can be customized/disabled with `/stat settings dig_display` and `/stat settings dig_display_color`.
* Added `extra` statistics: `ping`, `air`, `health`, `hunger`, `saturation`, `xp_level`, `bedrock_removed` (`/stat bedrock_removed` is now just a shortcut).
* Added `combined` statistics: cumulative statistics defined by the user with `/stat settings combined_stat`.
* Added `/stat print` to print to the chat the value of a stat of yours or of another player (even offline in the case of digs).
* Added carousels, highly configurable statistics slideshows: iterate through a list of stats over a certain time period.
* It's now possible to control certain aspects of the script with `/stat settings`, e.g. stat scoreboard color, dig display visibility/color, default dig type...
* Renamed `custom` statistics to `misc` statistics.
* The displayed statistic now gets restored if the script is reloaded.
* Improved the help menu and moved it to `/stat help`.
* Added a `bedrock_removed` scoreboard objective: this is completely unused in the app, but it may be useful when you have to fetch this statistic externally.
* Fixed a bug that would make the Total appear under players in the scoreboard.