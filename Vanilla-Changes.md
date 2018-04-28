### Block Breaking Changes

When breaking blocks with your fists, or the incorrect tool, blocks will take slower to mine, and not drop anything. The multiplier for the mining speed is based on the effective tool:
* pickaxe = 8x
* axe = 5x
* shovel / default modifier = 3x

There are exceptions to this rule. Leaves, gravel, and rocks will always drop when broken with your hands. Also, any block can be set to override this feature via the config setting `BREAKABLE`.

### Modified Block Drops

There are a few extra drops that can be obtained with no tool. These are the following:
* Leaves: Has a 20% chance of dropping a stick, increased to 50% when using a knife
* Tall Grass: Has a 70% chance of dropping plant fibers.
* Stone / Andesite / Granite / Diorite: Will drop three rocks when mined with a pickaxe instead of the block or cobblestone

### Modified Recipes

A number of recipes have been removed or changed. These include: All wooden and stone tools, crafting logs into planks and planks into sticks. NoTreePunching will also try and remove wood conversion recipes from Biome o Plenty, Traverse, and Rustic, if they are loaded.