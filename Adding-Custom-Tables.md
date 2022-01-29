You are able to create custom Crafting Table layouts via the mods config.

# Config Structure
Below are examples of two tables, showcasing various things you can define. Scroll further down for more info on options for tables.

```
{
  "tables": {
    "test_table": { // the block identifier, used for recipes, block states, ...
      "display_name": "Test Table",
      "width": 4,
      "height": 3,
      "block_entity": true, // Gives your block a block entity, meaning that items will stay in the table after closing the GUI.
      "generate_assets": true, // Automatically generates assets for a table based on a default model.
      "settings": {
        "material": "wood",
        "non_opaque": true,
        "hardness": 4,
        "resistance": 3
      },
      "requires_tool": true,
      "tags": [
        "minecraft:blocks/needs_stone_tool",
        "minecraft:blocks/mineable/pickaxe",
      ]
    },
    "test_table66": {
      "display_name": "Test Table 6x6",
      "width": 6,
      "height": 6,
      "block_entity": false,
      "normal_recipes": true, // Adds supports for recipes for the vanilla crafting table. Otherwise it can only craft its own recipes.
      "generate_assets": true,
      "color": "#7F76D1", // The GUI and table-top color (for default assets). When not included, uses default GUI colors.
      "settings": {
        "material": "wood",
        "non_opaque": true
      },
      "catalyst_slot": true, // adds an additional slot to use up an items durability or other resources like power added via API
      "tags": [
        "minecraft:blocks/needs_stone_tool",
        "minecraft:blocks/mineable/pickaxe",
      ]
    },
    "test_table77": {
      "display_name": "Test Table 7x7",
      "width": 7,
      "height": 7,
      "block_entity": true,
      "generate_assets": true,
      "color": "#7F76D1",
      "settings": {
        "material": "wood",
        "non_opaque": true
      },
      "catalyst_slot": true,
      "tags": [
        "minecraft:blocks/needs_stone_tool",
        "minecraft:blocks/mineable/pickaxe",
      ]
    }
  }
}
```

The elements are as follows:

tables: The JSON block that tables are entered in. If a tables block does not exist, the whole file will be treated as a tables block.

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