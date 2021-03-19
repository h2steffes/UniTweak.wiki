My test script that demos all functions
```
mods.unitweak.ie.removePressByOutputKind("plate");
mods.unitweak.ie.pressRecipe("block","ingot",<minecraft:stick>,0);

mods.unitweak.embers.stamperRemove("ingot");
mods.unitweak.embers.stamperAdd("block", <minecraft:stick>, 144);
mods.unitweak.embers.stamperAdd("ingot", <minecraft:stick>, 144, 5);
mods.unitweak.embers.stamperAdd("plate", <minecraft:stick>, 144, 1, <minecraft:stick>);

mods.unitweak.ie.removeCrusherByBothKind("dust", "ore");

mods.unitweak.ie.crusherTemplate("dust", "plate", 1024);
mods.unitweak.ie.crusherTemplate("plate", "ingot", 1024, 2, 2, <minecraft:gravel>, 0.1);
```
A useful example that changes the IE Crusher to output Magneticraft's rocky chunks instead of dusts for relevant ores.
```
mods.unitweak.ie.removeCrusherByBothKind("dust", "ore");
mods.unitweak.ie.crusherTemplate("rockyChunk", "ore", 1024, 1, 1, <minecraft:gravel>, 0.15);
```