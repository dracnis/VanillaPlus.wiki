All item have those nodes :

`MATERIAL` is the item material, is required. If not set or invalid will log it and return paper. Since some items have strange name they have some alias. All alias can have caps, ` `, `-` or `_` are allowed to match name.

<details><summary>Alias list</summary>

|Alias|Material|
|--|--|
|ironbar|IRON_FENCE|
|ironbars|IRON_FENCE|
|glasspane|THIN_GLASS|
|netherwart|NETHER_STALK|
|netherwarts|NETHER_STALK|
|slab|STEP|
|doubleslab|DOUBLE_STEP|
|stonebrick|SMOOTH_BRICK|
|stonebricks|SMOOTH_BRICK|
|stonestair|SMOOTH_STAIRS|
|stonestairs|SMOOTH_STAIRS|
|potato|POTATO_ITEM|
|carrot|CARROT_ITEM|
|brewingstand|BREWING_STAND_ITEM|
|cauldron|CAULDRON_ITEM|
|carrotonstick|CARROT_STICK|
|carrotonastick|CARROT_STICK|
|cobblestonewall|COBBLE_WALL|
|acaciawoodstairs|ACACIA_STAIRS|
|darkoakwoodstairs|DARK_OAK_STAIRS|
|woodslab|WOOD_STEP|
|doublewoodslab|WOOD_DOUBLE_STEP|
|repeater|DIODE|
|piston|PISTON_BASE|
|stickypiston|PISTON_STICKY_BASE|
|flowerpot|FLOWER_POT_ITEM|
|woodshowel|WOOD_SPADE|
|stoneshowel|STONE_SPADE|
|goldshowel|GOLD_SPADE|
|ironshowel|IRON_SPADE|
|diamondshowel|DIAMOND_SPADE|
|steak|COOKED_BEEF|
|cookedporkchop|GRILLED_PORK|
|rawporkchop|PORK|
|hardenedclay|HARD_CLAY|
|hugebrownmushroom|HUGE_MUSHROOM_1|
|hugeredmushroom|HUGE_MUSHROOM_2|
|mycelium|MYCEL|
|poppy|RED_ROSE|
|comparator|REDSTONE_COMPARATOR|
|skull|SKULL_ITEM|
|head|SKULL_ITEM|
|redstonetorch|REDSTONE_TORCH_ON|
|redstonelamp|REDSTONE_LAMP_OFF|
|glisteringmelon|SPECKLED_MELON|
|acacialeaves|Material.LEAVES_2|
|acacialog|Material.LOG_2|
|gunpowder|SULPHUR|
|lilypad|WATER_LILY|
|commandblock|COMMAND|
|dye|INK_SACK|
|diamondarmor|DIAMOND_BARDING|
|diamondhorsearmor|DIAMOND_BARDING|
|ironarmor|IRON_BARDING|
|ironhorsearmor|IRON_BARDING|
|goldarmor|GOLD_BARDING|
|goldenhorsearmor|GOLD_BARDING|
</details>

`AMOUNT` is the amount of the item.

`DATA` is the item data ( for block is type like wool color, otherwise it's durability )

`EXTRA` here you can add some extra tag, like `EXTRA_TYPE` for item requirement or `cmd` for command alias.

`UNBREAKABLE` will set the item unbreakable.

`NAME` is the name of the item.

`LORE` is a list of lore for the item. Note, default is purple and italic, set &r to have white line or any color you want.

`FLAG_LIST` is a list of [Item flag](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)

`ENCHANT` is a list of enchantment with enchantment as node and level as value.

<details><summary>Example</summary>

```
 ENCHANT:
  DURABILITY: 10
  DAMAGE_ALL: 10
```

</details>

**Leather armor**

`COLOR` is formatted like this : `red:green:blue` each value is color component from 0 to 255.

**Book**

`AUTHOR` is the author of the book.

`TITLE` is the title of the book.

`PAGES` is list of string, each one is a page of book.

**Banner**

`BASE` is the base color of the banner.

`PATTERN` is a list of pattern for the banner. Each pattern have [`COLOR`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) and [`TYPE`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html)

<details><summary>Example</summary>

```
 PATTERN:
  1:
   COLOR: WHITE
   TYPE: STRIPE_MIDDLE
  2:
   COLOR: WHITE
   TYPE: STRIPE_CENTER
  3:
   COLOR: WHITE
   TYPE: STRIPE_DOWNLEFT
  4: 
   COLOR: WHITE
   TYPE: STRIPE_DOWNRIGHT
  5:
   COLOR: RED
   TYPE: STRAIGHT_CROSS
  6:
   COLOR: RED
   TYPE: CROSS
```

</details>

**Skull**

`OWNER` is the skull owner.

**Potion**

`EFFECT_LIST` is list of potion effect with type as node.