A fire pit is created by throwing some lumber (Any log), some smaller pieces (three sticks), and some kindling (plant string) onto a block, then right clicking and holding with a fire starter. Smoke particles will appear, and then after a second, the items will be consumed and a fire pit will appear.

![Image showing creation of a fire pit](https://github.com/alcatrazEscapee/no-tree-punching/blob/1.12-1.0.0/img/wiki/fire_pit_creation.png)

Fire pits give off light when lit. While lit, they will constantly try and burn fuel, but at a much slower rate than a furnace. The downside is that, being cooler than a furnace, they can't burn fuel with a high burn time (such as coal), and are only able to cook food, not smelt ingots or other materials. They can cook food at approximately half the speed of a furnace. Additionally, sticks can be burned in a fire pit to create torches. They will burn very quickly.

![Image of fire pit GUI burning torches](https://github.com/alcatrazEscapee/no-tree-punching/blob/1.12-1.0.0/img/wiki/fire_pit_gui.png)

A fire pit can be extinguished by right clicking on it with a piece of sand, or by exposure to rain. A fire pit can be re-lit by right clicking on it with a fire starter, but this requires the fire pit to have some fuel in its fuel slot before it will re-light.

**Config Options**

`FIRE_CHANCE = 0.5`: Chance for the fire starter to start a fire

`COOK_MULT = 400`: Duration (in ticks) for fire pit recipes added by the furnace

`FUEL_MULT = 10`: Modifier for how much longer fuel lasts in a fire pit vs. a furnace

`FUEL_MAX = 800`: Maximum duration (in ticks) for a fuel to be used by a fire pit (Log = 300, Coal = 1600)