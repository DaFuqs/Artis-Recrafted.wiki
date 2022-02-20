You can add new recipes through JSON, using data packs . Each work similar to vanilla crafting table recipes, but with key differences to account for the catalyst slot.

# About Catalysts
Catalysts are placed in a special slot of an Artis table, right below the arrow in the gui. These can be used to give an additional cost to the recipe outside the actual pattern. This cost can be in a number of a certain item, durability from a certain tool, or something else entirely. Catalysts are made up of both an ingredient and a number of the cost to be extracted.

This cost can be extracted in various ways. For a cost of 5:

- if the item is a basic item, the table will consume 5 of that item.
- if the item has durability, the table will consume 5 durability from that item.

Mods may define their own behavior for costs, so a battery catalyst may consume 5 energy from that battery

# Data Pack Recipes

The type field in a recipe JSON will be the ID of the table immediately appended with _shaped or _shapeless, depending on which type of recipe you would like to create. Patterns and keys are set up as normal, but patterns have width and height limits based on the dimensions of the table instead of the standard 3x3.

The key difference in an Artis recipe is the existence of the catalyst and cost fields. The catalyst field takes a standard ingredient, and cost takes a number. These are used for the catalyst and its cost as described above.

# Example: Shaped Recipe
This sample recipe will be for a table registered as `test_table` at file data/artis/recipes/crafting_test.json:

```
{
   "type": "artis:test_table_shaped",
   "pattern": [
     "####",
     "####"
   ],
   "key": {
     "#": {
       "item": "minecraft:iron_ingot"
     }
   },
   "result": {
     "item": "minecraft:iron_block",
     "count": 2
   },
   "catalyst": {
     "item": "minecraft:diamond_pickaxe"
   },
   "cost": 10
}
```

# Example: Shapeless Recipe
This sample recipe will be for a table registered as `test_table66` at file data/artis/recipes/test_table66_shapeless.json:

```
{
  "type": "artis:test_table66_shapeless",
  "ingredients": [
    {
      "item": "minecraft:stone"
    },
    {
      "item": "minecraft:stone_axe"
    }
  ],
  "result": {
    "item": "minecraft:cobbled_deepslate"
  }
 } 
```

# More Examples
You can find more examples in the demo datapack at https://github.com/DaFuqs/Artis-Recrafted/tree/1.18/examples