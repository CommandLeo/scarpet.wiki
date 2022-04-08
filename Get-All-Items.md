## Info
A script to get all (survivable-obtainable) items in the game inside shulker boxes. If using the mode with only survival obtainables, a few "junk" items (filled maps, written books and uncraftable tipped arrows) will be excluded.

## How to install
Run the following commands in-game:
* `/carpet scriptsAppStore CommandLeo/scarpet/contents/programs`
* `/script download getallitems.sc`

## Commands
`/getallitems <category> [<stackability>]` - `<category>` is either `all` or `survival_obtainables`; `<stackability>` can be `all`, `stackables`, `64_stackables`, `16_stackables` or `unstackables`.  
Using the command with no arguments is equivalent to running `/getallitems survival_obtainables stackables`