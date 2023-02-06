The Matter Compressor is an advanced Furnace, capable of holding insane amounts of items in it's input slot.

![Matter Compressor Image](https://github.com/DaFuqs/Artis-Recrafted/blob/3.0.0-1.19.3/images/matter_compressor.png?raw=true)

## Notable Features
- Input supports NBT matching
- Inputs support counts > the items max stack size
- Outputs support NBT
- Outputs support a count
- The amount of used fuel per tick can vary per recipe (recipes can also be set to not consume furnace fuel at all)
- Recipes can be set to not use up the input item(s)
- The time each recipe takes is configurable
- Retains it's inventory when broken (to prevent hundrets of spilled items causing lag)

## Recipe Ideas
- "Singularity" type recipe, where 10.000 of a single item will be compressed into a single item
- "Energy Collecting" type recipe, where the ingredients are very cheap, but the duration is very long, acting as a time gate
- "Recplication" type recipe, where the input is getting duplicated, with high fuel or time cost
- "Primer" type recipe, where the input is a single hard to get item that is not used up, serving as a gate to genereate other items
- ...

## Recipe Definition
Recipes are written in json and supplied via data pack, just like Vanilla and Artis Crafting recipes. Recipe Type is `artis:condenser`.

- `group`: The recipe group string, used to cluster the recipe in recipe view mods, if they support it (optional; default: ``)
- `input`: An [IngredientStack](https://github.com/devs-immortal/Incubus-Core/wiki/1.-IngredientStacks), containing the sub tags `item`, `count` (optional) and a [nbt matchbook](https://github.com/devs-immortal/Incubus-Core/wiki/1.2-NBT-matching-via-Matchbooks) (optional)
- `fuel_per_tick`: How much fuel will be consumed per tick when smelting (optional; default: `1`)
- `time`: How many ticks the recipe takes to process (optional; default: `200`)
- `preserves_input`: `true` if the input should not be used up (optional; default: `false`)
- `result`: Sub tag containing `item` (identifier; required), `nbt` (nbt string, optional) and `count` (int, optional) of the recipe output

## Examples

Requiring 100 Iron shovels (unstackable items) as input
```json
{
  "type": "artis:condenser",
  "input": {
    "item": "minecraft:iron_shovel",
    "count": 100
  },
  "fuel_per_tick": 0,
  "preserves_input": true,
  "time": 100,
  "result": {
    "item": "minecraft:dirt",
    "nbt": "{Enchantments: [{id: \"minecraft:smite\", lvl: 1s}]}",
    "count": 5
  }
}
```

Requiring 100 Feathers (>max stack size) as input, using lots of fuel while not consuming the feathers on craft.
```json
{
  "type": "artis:condenser",
  "input": {
    "item": "minecraft:feather",
    "count": 100
  },
  "fuel_per_tick": 27,
  "preserves_input": true,
  "time": 360000,
  "result": {
    "item": "minecraft:snowball",
    "nbt": "{Enchantments: [{id: \"minecraft:sharpness\", lvl: 1s}]}",
    "count": 1
  }
}
```

# More Examples
You can find more examples in the demo derectory at https://github.com/DaFuqs/Artis-Recrafted/blob/3.0.0-1.19.3/examples/condenser_test_recipes/

![Example Recipes](https://github.com/DaFuqs/Artis-Recrafted/blob/3.0.0-1.19.3/images/matter_compressor_recipes.png?raw=true)