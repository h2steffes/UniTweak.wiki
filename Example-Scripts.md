My test script that demos all functions
```
mods.unitweak.IE.press.remove("plate");
mods.unitweak.IE.press.add("block","ingot",<minecraft:stick>,0);

mods.unitweak.embers.stamper.add("ingot", <minecraft:stick>, 144, 5);
mods.unitweak.embers.stamper.remove("ingot");
mods.unitweak.embers.stamper.add("block", <minecraft:stick>, 144);
mods.unitweak.embers.stamper.add("plate", <minecraft:stick>, 144, 1, <minecraft:stick>);

mods.unitweak.IE.crusher.remove("dust", "ore");

mods.unitweak.IE.crusher.add("dust", "plate", 1024);
mods.unitweak.IE.crusher.add("plate", "ingot", 1024, 2, 2, <minecraft:gravel>, 0.1);

mods.unitweak.embers.melter.add(1000, "ingot");
mods.unitweak.embers.melter.addSecondOutput(<liquid:gold>*10, <minecraft:iron_ingot>);
mods.unitweak.embers.melter.remove("plate");
```
A useful example that changes the IE Crusher to output Magneticraft's rocky chunks instead of dusts for relevant ores.
```
mods.unitweak.ie.crusher.rempve("dust", "ore");
mods.unitweak.ie.crusher.add("rockyChunk", "ore", 1024, 1, 1, <minecraft:gravel>, 0.15);
```