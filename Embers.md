# Stamper
## Add
`mods.unitweak.embers.stamper.add(String output,@NotNull IIngredient stamp, int liquidAmount, @Optional(valueLong = 1) int outputSize, @Optional IIngredient input)`

examples:
> mods.unitweak.embers.stamper.add("block", \<minecraft:stick\>, 144);

> mods.unitweak.embers.stamper.add("ingot", \<minecraft:stick\>, 144, 5);

> mods.unitweak.embers.stamper.add("plate", \<minecraft:stick\>, 144, 1, \<minecraft:stick\>);

## Remove
`mods.unitweak.embers.stamper.remove(String output)`

examples:
>mods.unitweak.embers.stamper.remove("ingot");