## Info

## Commands

## Changelog

### V2
* Completely rewrote almost all the code from scratch in order to improve performance and eliminate bugs
* Added new dig categories. The available ones now are: `combined_blocks` (default; sum of all blocks mined), `total` (sum of all tool uses) and individual categories for each kind of tool (`pick`, `pickshovel`, `shovel`, `axe`, `hoe`). Unlike `total`, `combined_blocks` counts blocks you destroyed by hand and can't be cheated by punching entities with a pickaxe.
* Statistics for offline players are now available for all dig categories.
* A convenient dig display is now visible in the tablist (it won't interfere with carpet loggers). It can be customized/disabled through `/stat settings`.
* Added `extra` statistics: `air`, `health`, `hunger`, `ping`, `saturation`, `xp_level`, `bedrock_removed` (`/stat bedrock_removed` is now just a shortcut).
* Use `/stat print` to print to chat the value of a stat of yours or of another player (even offline in the case of digs).
* Renamed `custom` statistics to `misc` statistics.