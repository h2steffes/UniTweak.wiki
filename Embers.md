# Stamper
## Add
`mods.unitweak.embers.stamperAdd(String output,@NotNull IIngredient stamp, int liquidAmount, @Optional(valueLong = 1) int outputSize, @Optional IIngredient input)`

examples:
> mods.unitweak.embers.stamperAdd("block", \<minecraft:stick\>, 144);

> mods.unitweak.embers.stamperAdd("ingot", \<minecraft:stick\>, 144, 5);

> mods.unitweak.embers.stamperAdd("plate", \<minecraft:stick\>, 144, 1, \<minecraft:stick\>);

## Remove
`mods.unitweak.embers.stamperRemove(String output)`

examples:
>mods.unitweak.embers.stamperRemove("ingot");