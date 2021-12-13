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

# Melter
## Add
`mods.unitweak.embers.melter.add(int liquidAmount, String input)`

examples:
>mods.unitweak.embers.melter.add(1000, "ingot");
## Remove
`mods.unitweak.embers.melter.remove(String input)`

examples:
>mods.unitweak.embers.melter.remove("plate");

# Geologic Separator
## Add
This method doesn't actually use UniDict but I thought it might be useful to include anyways. It adds a bonus output for melting recipe when you use the Geologic Seperator. Previously you had to create a new melting recipe to do this.
`mods.unitweak.embers.geologicSeparator.add(ILiquidStack bonus, IItemStack input)`

examples:
>mods.unitweak.embers.geologicSeparator.add(<liquid:gold>*10, <embers:ingot_copper>);

# Hearth Coil
## Add
`mods.unitweak.embers.hearthCoil.add(String outputKind, int outCount, String inputKind)`

examples:
>mods.unitweak.embers.hearthCoil.add("dust", 10, "plate");