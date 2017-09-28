This plugin allow you create some achievement. This is inside your `Achievement.yml`

## `SETTINGS`

Here are the settings for the achievements.

This is under settings section.

```
SETTINGS:
 ...
```
### `ANNOUNCE`

This is the message's path for the message sent when a player unlock an achievement.

### `STORAGE`

Is the storage you want use for save your achievements.

### `ACHIEVEMENT_ON_JOIN`

Should try to unlock achievement when player join ?

## `DISPLAY`

This is achievement display for achievement icon. Each node is an id usable in achievement icon.

This is under display section.

Note, the id must be between 1 and 127 inclusive ( should be large enough in a server ).

```
DISPLAY:
 ...
```

In each section you have `OWNED` and `UNOWNED` as node for icon.

<details>
 <summary>Example</summary>

```
...
 1:
  OWNED:
   TYPE: BASE
   IS_STATIC: false
   NAME_PATH: ACHIEVEMENT.OWNED.NAME
   LORE_PATH:
   - FORMAT.SPACE
   - ACHIEVEMENT.OWNED.LORE
   - FORMAT.SPACE
   - ACHIEVEMENT.OWNED.LORE2
   ITEM: 
    MATERIAL: wool
    DATA: 5
  UNOWNED: 
   TYPE: BASE
   IS_STATIC: false
   NAME_PATH: ACHIEVEMENT.UNOWNED.NAME
   LORE_PATH:
   - FORMAT.SPACE
   - ACHIEVEMENT.OWNED.LORE
   - FORMAT.SPACE
   - ACHIEVEMENT.PROGRESSION
   ITEM:
    MATERIAL: wool
    DATA: 8
```

</details>

## `ACHIEVEMENT_LIST`

Here you can create your achievements. This is under achievement list section.

```
ACHIEVEMENT_LIST:
 ...
```

Each achievement are created like this :

The node is the id of the achievement, it's a number. Note, for faster save each missing number will be added to the storage table. If you have lower than -32,768, equals to 0 or bigger than 32,767 the node will be ignored. ( I think 32,767 achievements in a server is large enough ).

Note, if id is negative, the achievement will reset if player is unloaded ( can create kind of quest ).

`NAME_PATH` is message component's path, link to the name of the achievement .

`LORE_PATH` is message component's path, link to the description of the achievement .

`ANNOUNCE` this achievement should be announced ?

`LISTEN` is a list of stat's id listened. That mean if the a player's stat with this id update that'll try unlock this achievement.

`REQUIREMENT` is the requirement required to unlock this achievement.

`REWARD` is the reward for unlocked this achievement.

<details>
 <summary>Example</summary>

```
...
 1:
  NAME_PATH: ACHIEVEMENT.1.NAME
  LORE_PATH: ACHIEVEMENT.1.LORE
  ANNOUNCE: true
  LISTEN:
   - 1
  REQUIREMENT:
   1:
    TYPE: STAT
    ID: 1
    AMOUNT: 1
    KEEP: true
    RESET: true
    NAME_PATH: STAT.1
    FORMAT: FORMAT.STAT.1
  REWARD:
   coin:
    TYPE: CURRENCY
    ID: 1
    AMOUNT: 100
   title:
    TYPE: TITLE
    ID: 1
```

</details>