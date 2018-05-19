No Tree Punching has craft tweaker support for each of the crafting mechanics it has currently implemented. Syntax is below

### Charcoal Forge

    import mods.notreepunching.Forge;
    
    Forge.add(IItemStack input, IItemStack output, int temperature);
    Forge.remove(IItemStack output);

Temperature can range from 0 (Inactive) to 600 (Active, without surrounding blocks), to 1000 (Active), to 1500 (Active, with bellows (NOT IMPLEMENTED YET))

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