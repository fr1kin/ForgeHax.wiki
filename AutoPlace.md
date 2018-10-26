WIP

Player > **AutoPlace** allows you to automatically and selectively place blocks around you if they match the placement criteria.

`.autoplace enabled <0/1>`

`.autoplace config ...` - Saved selection configs

     `config list` - List all the current configs

     `config save <name>` - Save current setup

     `config load <name>` - Load config

     `config delete <name>` - Delete a configuration



`.forgehax sides ...` - Sides to place the blocks on

     `sides list` - List all the current added sides

     `sides add [side]` - Add side to the list

     `sides remove [side]` - Remove side from the list

There're 6 sides: UP, DOWN, NORTH, SOUTH, EAST, WEST & _ALL_

If no side is given, it will add the side of the block your character _is looking at_. You can also use short names to select a side: "no" is unique letters for North. Lastly "all" will select all sides.

use - Will try to use the selected item on the target blocks instead of placing
whitelist - Makes the target list function as an inclusive list
cooldown - Block place delay to use after placing a block. Set to 0 to disable
render - Show which blocks are currently visible and being targeted
client-angles - Sort the blocks to place by the clients angle instead of the servers
reset - Reset to the setup process
info - Print info about the mod