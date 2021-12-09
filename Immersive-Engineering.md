# Metal Press
## Adding new recipes
`mods.unitweak.IE.press.add(String outputKind, String inputKind, IItemStack mold, int energy, @Optional int outCount, @Optional int inputSize)`

for example:
> mods.unitweak.IE.press.add("block","ingot",\<minecraft:stick\>,0,2,18);

will create Metal Press recipes which turn 18 ingots into 2 corresponding blocks for resources which have both ingots and blocks. It will require sticks as the mold item and take 0 energy.
## Removing recipes
`mods.unitweak.IE.press.remove(String outputKind)`

for example:
> mods.unitweak.IE.press.remove("plate");

will remove all Metal Press recipes that output plates
# Crusher
## Removing
`mods.unitweak.IE.crusher.remove(String outputKind, String inputKind)`

for example:
>mods.unitweak.IE.crusher.remove("dust", "ore");
## Adding
`mods.unitweak.ie.crusher.add(String outputKind, String inputKind, int energy, int outCount, int inputSize, @Optional IItemStack secondaryOutput, @Optional double secondaryChance)`

for example:
> mods.unitweak.IE.crusher.add("rockyChunk", "ore", 1024, 1, 1, <minecraft:gravel>, 0.15);