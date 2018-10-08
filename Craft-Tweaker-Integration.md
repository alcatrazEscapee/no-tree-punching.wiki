No Tree Punching has craft tweaker support for each of the crafting mechanics it has currently implemented. Syntax is below. Note that where `IIngredient` is used, the recipe can support ore dictionary ingredients, such as `<ore:ingotIron>`, and where `IItemStack` is used, the ingredient must be an item stack, such as `<minecraft:iron_ingot>`

### Config Options:

```
import mods.notreepunching.NoTreePunching;

// This adds an item to a list. The actual drop is selected from this list at random.
NoTreePunching.addKnifeGrassDrop(IItemStack drop);
```

### Firepit

```
import mods.notreepunching.FirePit;

Firepit.add(IItemStack input, IItemStack output);
Firepit.remove(IItemStack output);
```

### Knife Cutting

```
import mods.notreepunching.Knife;

Knife.add(IItemStack input, IItemStack output);
Knife.remove(IItemStack input);
```

Note that Knife recipes are removed via the input item, as that is the unique entry.