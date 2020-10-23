# Metal Press
## Adding new recipes
`mods.unitweak.ie.pressRecipe(String outputKind, String inputKind, IItemStack mold, int energy, @Optional int outCount, @Optional int inputSize)`

for example:
> mods.unitweak.ie.pressRecipe("block","ingot",<minecraft:stick>,0,2,18);

will create Metal Press recipes which turn 18 ingots into 2 corresponding blocks for resources which have both ingots and blocks