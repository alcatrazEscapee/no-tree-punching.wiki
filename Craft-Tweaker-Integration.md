No Tree Punching has craft tweaker support for each of the crafting mechanics it has currently implemented. Syntax is below. Note that where `IIngredient` is used, the recipe can support ore dictionary ingredients, such as `<ore:ingotIron>`, and where `IItemStack` is used, the ingredient must be an item stack, such as `<minecraft:iron_ingot>`

### Config Options:

```
import mods.notreepunching.NoTreePunching;

// This adds an item to a list. The actual drop is selected from this list at random.
NoTreePunching.addKnifeGrassDrop(IItemStack drop);

// This adds a log -> wood plank mapping. This will be used for wood chopping. Technically any item stack is supported, but it will only function with axes and make a wood chopping sound.
// Pack makers: this should only be used if you 
NoTreePunching.addWoodChoppingRecipe(IItemStack input, IItemStack output);
```

### Firepit

```
import mods.notreepunching.FirePit;

FirePit.add(IIngredient input, IItemStack output);
FirePit.remove(IIngredient input);
```

### Knife Cutting

```
import mods.notreepunching.Knife;

Knife.add(IIngredient input, IItemStack outputs...);
Knife.remove(IIngredient input);
```