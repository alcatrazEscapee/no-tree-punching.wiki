No Tree Punching has craft tweaker support for each of the crafting mechanics it has currently implemented. Syntax is below. Note that where `IIngredient` is used, the recipe can support ore dictionary ingredients, such as `<ore:ingotIron>`, and where `IItemStack` is used, the ingredient must be an item stack, such as `<minecraft:iron_ingot>`

Additionally, NTP provides some Craft Tweaker hooks for a few game mechanics that are better suited to scripting rather than a config setting.

### Config Options:

```
import mods.notreepunching.NoTreePunching;

// This adds an item to a list. The actual drop is selected from this list at random.
NoTreePunching.addKnifeGrassDrop(IItemStack drop);
```

### Charcoal Forge
```
import mods.notreepunching.Forge;
    
Forge.add(IIngredient input, IItemStack output, int temperature);
Forge.remove(IItemStack output);
```

Temperature can range from 0 (Inactive) to 600 (Active, without surrounding blocks), to 1000 (Active), to 1500 (Active, with bellows)

### Firepit

```
import mods.notreepunching.Firepit;

Firepit.add(IItemStack input, IItemStack output);
Firepit.remove(IItemStack output);
```

### Knife Cutting

```
import mods.notreepunching.Knife;

Knife.add(IItemStack input, IItemStack output);
Knife.remove(IItemStack input);
```

Note that Knife recipes are removed via the input item, as that is the unique entry. Support for adding multiple outputs will be added in a later update.

### Grindstone

```
import mods.notreepunching.Grindstone;

Grindstone.add(IIngredient input, IItemStack output);
Grindstone.remove(IItemStack output);
```

### Blast Furnace

```
import mods.notreepunching.BlastFurnace;

BlastFurnace.add(IIngredient input, IItemStack output, int temperature);
BlastFurnace.remove(IItemStack input);
```

Blast furnace temperature will range from 800 (minimum) to 1400 (maximum), where the amount of charcoal above the blast furnace, as well as the presence of bellows increase the temperature. Steel recipes all require 1050, which equates to an almost max size structure without bellows, or any structure with bellows.