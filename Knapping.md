In order to create flint shards, necessary for [flint tools](./FlintTools), flint must be knapped. In order to do this, a piece of flint, and a stone type block is required. Simply right click the flint on the stone - you will hear a tap as you bash the flint on the rock. Keep knapping, and flint will be consumed, with a chance to produce two flint shards.

![Knapping In Action](https://github.com/alcatrazEscapee/no-tree-punching/blob/1.15.x/img/knapping.png?raw=true)

### Configuration

Any item under the item tag `notreepunching:flint_knappable` can be knapped into two flint shards.

There are two configuration options, present in the **Server** config:

```toml
# The chance to consume a piece of flint when knapping
flintKnappingConsumeChance = 0.4

# The chance to produce flint shards if a piece of flint has been consumed while knapping
flintKnappingSuccessChance = 0.7
```
