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