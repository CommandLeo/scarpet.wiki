## Info

A tool to easily insert random items inside containers. Useful to test main storages or other storage tech contraptions.

## How to install
Run the following commands in-game:
* `/carpet scriptsAppStore CommandLeo/scarpet/contents/programs`
* `/script download randomizer.sc`

## Commands

`/randomizer create <name> items <items>` - Creates a table from a list of items

`/randomizer create <name> fromContainer [<pos>]` - Creates a table from the items inside the container you are looking at or at the specified coordinates

`/randomizer create <name> fromArea <start> <end>` - Creates a table from the blocks within the specified coordinates

`/randomizer delete <table>` - Deletes a table

`/randomizer merge <table1> <table2> <name>` - Merges two tables into a new one

`/randomizer list` - Lists all existing tables

`/randomizer info <table>` - Displays information about a table

`/randomizer insert <mode> <table> [<pos>]` - Inserts the table in the container you are looking at or at the specified coords

`/randomizer export <mode> <table>` - Exports the table as a loot table in a datapack