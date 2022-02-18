Via the mods config you have the ability to choose between three ways of adding custom crafting tables:
- Registering a completely new, dedicated crafting table (default)
- Using an existing Block. Example: right clicking on a Fletching Table opening a crafting menu
- Using an existing Item. Example: right clicking with a stick opening a crafting menu

## Config Structure
`tables`: The JSON block that table types are entered in. If a `tables` block does not exist, the whole file will be treated as a single `table type` block (in case you just want to register a single table).

## Table type

The key of a table type object must be a valid Identifier. It will be used as the ID for registering both the block and the table type itself. May not collide with other tables, or block or item IDs. Tables can have the following options:

- `display_name`: The name used for the this tables block
- `width`: How many columns the table will have. See note below. Required.
- `height`: How many rows the table will have. See note below. Required.
- `generate_assets`: Whether Artis should generate a blockstate and model for the table. Optional; defaults to false if not present.
- `color`: The color to be used for the table's GUI, and to be displayed on the generated model. Optional; defaults to having a vanilla-colored GUI and no color overlay on the model.
- `block_entity`: Whether or not a table should have a block entity. Currently all this means is whether or not an item will keep it's contents inside when closed.
- `catalyst_slot`: true if the table should have an additional slot to specify additional costs
- `normal_recipes`: Whether a table should support normal vanilla crafting recipes. Optional; defaults to false if not present.
- `settings`: The block settings this tables block should have. Optional; defaults to a copy of the vanilla crafting table's settings if not present.
- `tags`: A list of block tags the crafting table should be added in for stuff like breakability. It will also always be added to "artis:crafting_tables"

## About table size
The width and height parameters can technically be any number between 1 and 9. However, it is not recommended to have either a width or height above 7 slots. This can cause some issues with auto-sized guis, due to the gui simply being too large to fit on a standard screen.