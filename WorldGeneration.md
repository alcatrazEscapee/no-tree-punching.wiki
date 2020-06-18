No Tree Punching adds small loose rocks (of all rock types) that spawn anywhere. They can be broken without any tool, or picked up by right clicking. These rocks can be then crafted into cobblestone.

![Loose Rocks](https://github.com/alcatrazEscapee/no-tree-punching/blob/1.15.x/img/loose_rocks.png?raw=true)

### Configuration

The block tag `notreepunching:loose_rock_placeable_on` controls what blocks loose rocks can spawn on during world generation. The exact type of rock is chosen by the first recognized block found underneath (for instance, andesite will create an andesite rock, sand or sandstone will create a sandstone rock, etc.)

In addition there are two **Common** config options:

```toml
#Enable loose rock spawning. Note: this requires a MC restart to take effect.
enableLooseRockSpawning = true

#How common loose rocks are.  Note: this requires a MC restart to take effect.
looseRockFrequency = 12
```
