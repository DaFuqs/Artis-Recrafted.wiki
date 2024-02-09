Via the mods config you have the ability to choose between three ways of adding custom crafting tables:
- Registering a completely new, dedicated crafting table
- Using an existing Block. Example: right clicking on a Fletching Table opening a crafting menu
- Using an existing Item. Example: right clicking with a stick opening a crafting menu

## Config Entries
The key of a table type object must be a valid Identifier.

If you use the id of an existing block or item, that item or block will be usable to open the crafting gui.
If you enter a string, Artis will register a new table.

Each table entry has the following settings:

- `display_name`: The name used for the this tables block
- `width`: How many columns the table will have. See note below. Required.
- `height`: How many rows the table will have. See note below. Required.
- `color`: The color to be used for the table's GUI, and to be displayed on the generated model. Optional; defaults to having a vanilla-colored GUI and no color overlay on the model.
- `block_entity`: Ony valid for custom tables. `true` makes the table keep it's inventory when the gui is closed
- `catalyst_slot`: true if the table should have an additional slot to specify additional costs
- `normal_recipes`: Whether a table should support normal vanilla crafting recipes. Optional; defaults to false if not present.
- `settings`: Only for custom blocks. See below for details. The block settings this tables block should have. Optional; defaults to a copy of the vanilla crafting table's settings
- `tags`: A list of block tags the crafting table should be added in for stuff like breakability. It will also always be added to "artis:crafting_tables"

## Possible entries for the Settings-Key
- `copy` (block iddentifier): Copy all settings from an existing block
- `requires_tool` (boolean): Wether or not the block should require the correct tool to drop as an item. Defaults to false
- `collidable` (boolean): Wether or not the block should have a collidable hitbox. Defaults to true
- `non_opaque` (boolean): Wether or not the block should be translucent. Should be set to true on most tables, unless you use texture packs to make it a full blocks for performance or aesthetics. Defaults to false.
- `light_level` (0-15): The amount of light the block should emit. Defaults to 0
- `hardness` (float): How long it should take to mine that block. Defaults to 3.0
- `resistance` (float): How resistant the block should be to explosions. Defaults to 3.0
- `slipperyness` (float): How slippery the block should be when standing on it. Defaults to 0.0
- `break_instantly` (boolean): If true the block instantly gets destroyed on hit

## About table size
The width and height parameters can technically be any number between 1 and 9. However, it is not recommended to have either a width or height above 7 slots. This can cause some issues with auto-sized guis, due to the gui simply being too large to fit on a standard screen.

## Example

```json
{
  "minecraft:fletching_table": {
    "type": "existing_block",
    "normal_recipes": true,
    "width": 1,
    "height": 3,
    "catalyst_slot": true
  },
  "minecraft:stick": {
    "type": "existing_item",
    "width": 2,
    "height": 3,
    "catalyst_slot": false
  },
  "test_table43": {
    "display_name": "Test Table 4x3",
    "width": 4,
    "height": 3,
    "block_entity": true,
    "settings": {
      "copy": "minecraft:crafting_table",
      "non_opaque": true,
      "hardness": 4,
      "resistance": 3
    },
    "requires_tool": true,
    "tags": [
      "minecraft:blocks/needs_stone_tool",
      "minecraft:blocks/mineable/pickaxe"
    ]
  },
  "test_table66": {
    "display_name": "Test Table 6x6",
    "width": 6,
    "height": 6,
    "normal_recipes": true,
    "block_entity": false,
    "color": "#7F76D1",
    "settings": {
      "material": "wood",
      "non_opaque": true
    },
    "catalyst_slot": true,
    "tags": [
      "minecraft:blocks/needs_stone_tool",
      "minecraft:blocks/mineable/pickaxe"
    ]
  },
  "test_table77": {
    "display_name": "Test Table 7x7",
    "width": 7,
    "height": 7,
    "block_entity": true,
    "color": "#7F76D1",
    "settings": {
      "material": "wood",
      "non_opaque": true
    },
    "catalyst_slot": true,
    "tags": [
      "minecraft:blocks/needs_stone_tool",
      "minecraft:blocks/mineable/pickaxe"
    ]
  }
}
```