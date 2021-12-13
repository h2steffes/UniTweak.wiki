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
`removeForInput(String inputKind)`

`removeForOutput(String outputKind)`

for example:
>mods.unitweak.IE.crusher.removeForOutput("dust");

>mods.unitweak.IE.crusher.removeForInput("ore");
## Adding
`mods.unitweak.ie.crusher.add(String outputKind, String inputKind, int energy, int outCount, int inputSize, @Optional IItemStack secondaryOutput, @Optional double secondaryChance)`

for example:
> mods.unitweak.IE.crusher.add("rockyChunk", "ore", 1024, 1, 1, <minecraft:gravel>, 0.15);

# Arc Furnace
## Add
`mods.unitweak.IE.arcFurnace.add(String outputKind, String inputKind, IItemStack slag, int time, int energyPerTick, @Optional(valueLong = 1) int outCount, @Optional(valueLong = 1) int inputSize, @Optional IIngredient[] additives, @Optional String specialRecipeType)`

example:
>mods.unitweak.IE.arcFurnace.add("dust", "plate", <minecraft:stick>, 10, 10);
## Remove
Really make sure you know what you're doing with this one. I honestly don't know what it would be good for but I included it anyways. If you tell it to remove ingot recipes it will remove **all** the arc furnace's default recipes.
`mods.unitweak.IE.arcFurnace.remove(String outputKind)`

example:
>mods.unitweak.IE.arcFurnace.remove("ingot");

# Refinery
## biodieselIngredients
This method doesn't actually use UniDict but I thought it might be useful to include anyways. It creates refinery recipes that output biodiesel for all combinations of the given ethanol and plant oil arrays. You don't need to specify IE's own ethanol and plant oil, they will be automatically be included in the combinations.
`mods.unitweak.IE.refinery.biodieselIngredients(ILiquidStack[] plantOils, ILiquidStack[] ethanols)`

examples:
>mods.unitweak.IE.refinery.biodieselIngredients([<liquid:alchemical_redstone>*20,<liquid:aluminum>*5],[<liquid:water>*50,<liquid:bronze>*10]);