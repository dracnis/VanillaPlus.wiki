## Potion

Each potion effect are created with those node :

`DURATION` is the time in second, default is 120.

`LEVEL` is the level of the potion, default is 1.

`AMBIANT` is if particles are ambient ( less visible ).

`PARTICLE` only in 1.8 or higher, if display particle or not.

Note, if not specified, type is `EFFECT` node, otherwise is node name.

## Recipe

You can create recipes like this :

`ITEM` is the item to create.

`TYPE` is the type of recipe, can be `SHAPED`, `SHAPELESS` or `FURNACE`.

### `SHAPED`

Shaped recipe is classic recipe, like diamond sword, enchanting table ...

`SHAPE` is the shape of the recipe, can be 1, 2 or 3 line with letter. Note, for air just put a space ( " D " ).

`ITEM_LIST` is list of section with char as key and material as value. Note if want material data, value is section with `MATERIAL` for the material and `DATA` for the data.

<details><summary>Example</summary>

```
...
 ITEM:
  MATERIAL: diamond
  AMOUNT: 16
 TYPE: SHAPPED
 SHAPE:
  - WDW
  - DSD
  - WDW
 ITEM_LIST:
  D: diamond_sword
  W:
   MATERIAL: WOOL
   DATA: 3
  S: netherstar
```

</details>

### `SHAPELESS`

Shapeless recipe is like book, flint and steel, ...

`ITEM_LIST` is list of section with char as key and material as value. Note if want material data, value is section with `MATERIAL` for the material and `DATA` for the data.

<details><summary>Example</summary>

```
...
 ITEM:
  MATERIAL: diamond
  AMOUNT: 1
  NAME: "&4Idiot"
 TYPE: SHAPELESS
 ITEM_LIST:
  A: diamond
  B: diamond
```

</details>

### `FURNACE`

Furnace recipe, no need to explain.

`FROM` is the item material to burn. Note if want material data, value is section with `MATERIAL` for the material and `DATA` for the data.

<details><summary>Example</summary>

```
...
 ITEM:
  MATERIAL: diamond
  AMOUNT: 1
 TYPE: FURNACE
 FROM: coal block
```

</details>