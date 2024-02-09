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
- `color`: The color to be used for the table's GUI, and to be displayed on the generated model. Optional; defaults to having a vanilla-colored GUI and no color overlay on the model.
- `block_entity`: Whether or not a table should have a block entity. Currently all this means is whether or not an item will keep it's contents inside when closed.
- `catalyst_slot`: true if the table should have an additional slot to specify additional costs
- `normal_recipes`: Whether a table should support normal vanilla crafting recipes. Optional; defaults to false if not present.
- `settings`: The block settings this tables block should have. Optional; defaults to a copy of the vanilla crafting table's settings if not present
- `tags`: A list of block tags the crafting table should be added in for stuff like breakability. It will also always be added to "artis:crafting_tables"

## Possible entries for the Settings-Key
- `copy` (block iddentifier): Copy all settings from an existing block
- `requires_tool` (boolean): Wether or not the block should require the correct tool to drop as an item. Defaults to false
- `material_color` (color name): What color the block should have on maps
- `collidable` (boolean): Wether or not the block should have a collidable hitbox. Defaults to true
- `non_opaque` (boolean): Wether or not the block should be translucent. Should be set to true on most tables, unless you use texture packs to make it a full blocks for performance or aesthetics. Defaults to false.
- `sounds` (group): What sounds the block should use for placing, breaking, ...
- `light_level` (0-15): The amount of light the block should emit. Defaults to 0
- `hardness` (float): How long it should take to mine that block. Defaults to 3.0
- `resistance` (float): How resistant the block should be to explosions. Defaults to 3.0
- `slipperyness` (float): How slippery the block should be when standing on it. Defaults to 0.0
- `break_instantly` (boolean): If true the block instantly gets destroyed on hit

For all possible values for `material_color` and `sounds` check the list at https://github.com/DaFuqs/Artis-Recrafted/blob/1.18/src/main/java/io/github/alloffabric/artis/util/BlockSettingsParser.java

## About table size
The width and height parameters can technically be any number between 1 and 9. However, it is not recommended to have either a width or height above 7 slots. This can cause some issues with auto-sized guis, due to the gui simply being too large to fit on a standard screen.

# Examples
# Examples - Dedicated Tables
Below are examples of two tables, showcasing various things you can define. Scroll further down for more info on options for tables.
Use `"artis:test_table_shaped"` or `"artis:test_table_shapeless"` as recipe type.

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

# Example - Existing Block Table
Right clicking a fleting table will bring up a 1x3 crafting grid, including a catalyst slot. Use `"minecraft:fletching_table_shaped"` or `"minecraft:fletching_table_shapeless"` as recipe type.

Because Fabrics mod load order is nondeterministic you should always use a `"display_name"` when referencing blocks from other mods, otherwise Artis may not be able to fetch that blocks name.

```
{
  "tables": {
    "minecraft:fletching_table": {
      "type": "existing_block",
      "normal_recipes": true,
      "width": 1,
      "height": 3,
      "catalyst_slot": true
    },
    "spectrum:white_block": {
      "type": "existing_block",
      "display_name": "White Crafting",
      "normal_recipes": true,
      "width": 1,
      "height": 3,
      "catalyst_slot": true
    },
  }
}
```

# Example - Existing Item Table
Right clicking a stick will bring up a 2x3 crafting grid. Use `"minecraft:stick_shaped"` or `"minecraft:stick_shapeless"` as recipe type.

Because Fabrics mod load order is nondeterministic you should always use a `"display_name"` when referencing items from other mods, otherwise Artis may not be able to fetch that blocks name.

```
{
  "tables": {
    "minecraft:stick": {
      "type": "existing_item",
      "width": 2,
      "height": 3
    }
  }
}
```