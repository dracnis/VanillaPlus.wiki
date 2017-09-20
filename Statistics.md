This plugin allow create new kind of statistic, you still can use the vanilla statistics and store all of them in different kind of storage.

This is inside `Stat.yml` file

## `SETTINGS`

Here are the settings for the statistics. This is under settings section.

```
SETTINGS:
 ...
```

### `STORAGE`

Is the storage you want use to save your statistics.

## `STAT_LIST`

Here you can create your statistics. This is under stat list section.

```
STAT_LIST:
 ...
```

Each statistic are created like this :

The node is the id of the statistic, it's a number. Note, for faster save each missing number will be added to the storage table. If you have lower than 1 or bigger than 32,767 the node will be ignored. ( I think 32,767 titles in a server is large enough ).

`NAME_PATH` is message component's path, link to the name of the statistic.

`ALIAS` is the alias of the statistic.

<details>
<summary>Type list</summary>

### `BASE` ( Free )

This is the default stat type, will not update without plugin. Don't have additional fields.

Note, if you use multiple server and want load the statistic but not increment it, you can change the type and set it to `BASE` to disable auto change. ( Like minigame kills, but don't want increment it if kill on survival ).

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : BASE
  NAME_PATH: STAT.1.NAME
  ALIAS: firstStat

```

</details>

### `BLOCK_BREAK` ( Powered )

This one allow you to count block break in real time.

`MATERIAL` is the material to count.

`ALLOW_GAMEMODE` default false, if true will count even if in creative mode.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : BLOCK_BREAK
  NAME_PATH: STAT.1.NAME
  MATERIAL: MOB_SPAWNER
  ALIAS: breakspawner
```

</details>

### `DEATH` ( Free )

This one allow you to count player VanillaPlus death.

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : DEATH
  NAME_PATH: STAT.1.NAME
  ALIAS: death
```

</details>

### `FOOD` ( Free )

This one allow you to count how many VanillaPlus food player eat.

`FOOD` is food type defined in `Extra.yml` file.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : FOOD
  NAME_PATH: STAT.1.NAME
  FOOD: napple
  ALIAS: napple
```

</details>

### `JOIN` ( Powered )

This one allow you to count how many time player join.

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : JOIN
  NAME_PATH: STAT.1.NAME
  ALIAS: join
```

</details>

### `KILL` ( Free )

This one allow you to count how many kill a player did.

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : KILL
  NAME_PATH: STAT.1.NAME
  ALIAS: KILL
```

</details>

### `LOAD` ( Powered )

This one allow you to count how many time a player has been loaded.

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : LOAD
  NAME_PATH: STAT.1.NAME
  ALIAS: LOAD
```

</details>

### `MULTI` ( Powered )

This one will increase each time one of listed statistics will increment.

`LISTEN` is list of listened statistics. Note, you can't listen statistics created after this one.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : MULTI
  MULTI:
   - -2
   - -1 
  NAME_PATH: STAT.1.NAME
  ALIAS: MULTI
```

</details>

### `PVE_DAMAGE` ( Free )

This one will count pve damage you toke in percent of default health amount ( x5 in fact ). 

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : PVE_DAMAGE
  NAME_PATH: STAT.1.NAME
  ALIAS: PVE_DAMAGE
```

</details>

### `PVP_DAMAGE` ( Free )

This one will count pvp damage you toke in percent of default health amount ( x5 in fact ). 

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : PVP_DAMAGE
  NAME_PATH: STAT.1.NAME
  ALIAS: PVP_DAMAGE
```

</details>

### `PVP_DAMAGE_DONE` ( Free )

This one will count pvp damage you done in percent of default health amount ( x5 in fact ). 

This statistics don't have additional fields.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : PVP_DAMAGE_DONE
  NAME_PATH: STAT.1.NAME
  ALIAS: PVP_DAMAGE_DONE
```

</details>

### `VANILLA` ( Free )

This one will use vanilla objectives, the alias will be the objective name. 

`SCORE_TYPE` is the objective type.

<details>
<summary>Example</summary>

```
...
 1:
  TYPE : VANILLA
  SCORE_TYPE: stat.killEntity.Cow
  NAME_PATH: STAT.1.NAME
  ALIAS: cowkill
```

</details>

</details>