## Info

A tool to easily insert random items inside containers. Useful to test main storages or other storage tech contraptions.

## How to install
Run the following commands in-game:
* `/carpet scriptsAppStore CommandLeo/scarpet/contents/programs`
* `/script download randomizer.sc`

## Commands

`/randomizer create <name> items <items>` - Creates a table from a list of items  

`/randomizer create <name> fromContainer [<pos>]` - Creates a table from the items inside the container you are looking at or at the specified coords  

`/randomizer create <name> fromArea <start> <end>` - Creates a table from the blocks within the specified coordinates  

`/randomizer delete <table>` - Deletes a table  

`/randomizer clone <table> <name>` - Creates a new table with the content of another table  

`/randomizer list` - Lists all existing tables  

`/randomizer info <table>` - Displays information about a table  

`/randomizer view <table>` - Displays the content of a table inside a fancy GUI  

`/randomizer edit <table>` - Prints a menu to edit a table  

`/randomizer edit <table> add items <items>` - Adds items to a table  

`/randomizer edit <table> add fromTable <table>` - Adds items to a table from another table  

`/randomizer edit <table> remove items <items>` - Removes items from a table  

`/randomizer edit <table> remove fromTable <table>` - Remove from a table the items contained in another table  

`/randomizer insert <mode> <table> [<pos>]` - Inserts the table in the container you are looking at or at the specified coords  

`/randomizer export <mode> <table>` - Exports the table as a loot table in a datapack

## Changelog

### V2
* Revamped the codebase.
* Added the `/randomizer edit` subcommand to edit the contents of a table.
* Added the `/randomizer clone` subcommand to create a new table identical to an existing one.
* Added the `/randomizer view` subcommand to view the contents of a table in a GUI.
* Added a confirmation prompt to `/randomizer delete`.
* Implemented NBT tag support to table reading and table creation from a container.
* Improved block to item conversion when creating a table from an area.
