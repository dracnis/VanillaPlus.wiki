Menu are created with Icon in inventory, here you can configure the icons. This is inside `Icon.yml` file.

This file is for optimizing time in menu configuration if you use same icon multiple times.

## `SETTINGS`

Here are the settings for the icons. This is under settings section.

```
SETTINGS:
 ...
```

`FILL` is icon alias name. Is the default icon in menu, if defined, all empty slot in menu will be filled with this icon.

## `ICON_LIST`

Here you can create some icons aliases. This is under icon list section.

```
ICON_LIST:
 ...
```

<details>
<summary>Type list</summary>

* [Achievement](https://github.com/dracnis/VanillaPlus/wiki/Icon#achievement)
* [Base](https://github.com/dracnis/VanillaPlus/wiki/Icon#base)
* [Extended](https://github.com/dracnis/VanillaPlus/wiki/Icon#extended)
* [Title](https://github.com/dracnis/VanillaPlus/wiki/Icon#title)

### `ACHIEVEMENT`

This icon allow you to display achievement.

`ID` this is the achievement's id, log if invalid.

`DISPLAY` this is display id, you can found it in `Achievement.yml` file.

`SHOW_LOCKED_REQUIREMENT` if true will display requirement on locked achievement. Default is true.

`SHOW_LOCKED_REWARD` if true will display reward on locked achievement. Default is true.

`SHOW_UNLOCKED_REQUIREMENT` if true will display requirement on owned achievement. Default is false.

`SHOW_UNLOCKED_REWARD` if true will display reward on owned achievement. Default is false.

`REQUIREMENT_MESSAGE` if `SHOW_LOCKED_REQUIREMENT` or `SHOW_UNLOCKED_REQUIREMENT` is true, this message will be displayed before requirements.

`REWARD_MESSAGE` if `SHOW_LOCKED_REWARD` or `SHOW_UNLOCKED_REWARD` is true, this message will be displayed before rewards.

<details>
<summary>Example</summary>

```
 ...
  TYPE: ACHIEVEMENT
  ID: 33
  DISPLAY: 1
  SHOW_LOCKED_REQUIREMENT: true
  SHOW_LOCKED_REWARD: true
  SHOW_UNLOCKED_REQUIREMENT: false
  SHOW_UNLOCKED_REWARD: false
  REWARD_MESSAGE: FORMAT.REWARD 
```

</details>

### `BASE`

It's the basic icon.

`ITEM` under this node you can create your item.

`SKULL_SELF` if true and item is player skull, will display menu's owner's skull.

`CLOSE` if true will close the menu when click.

`MOVE` if true, allow you to move the item, but slot will still have the same functionality.

`NAME_PATH` is message component's path, allow name translation.

`LORE_PATH` is message component's path list, allow lore translation. Note you can use only one message with `\n` to split line, if you use only one message you can set in one line like : `LORE_PATH: MENU.ECHANGE.12.LORE`

<details>
<summary>Example</summary>

```
 ...
  ITEM:
   MATERIAL: stainedglasspane
   DATA: 7
   NAME: "§8[§4-§8]"
```

</details>

### `EXTENDED`

Extend the basic icon.

`NO_VIEW_ICON` this node allow you to create default node if can't see this one. Note, you can crate them in cascade.

`COMMAND` here are command for click types, name of command node is the click type. Note, if your click type is note defined will try to use `LEFT`'s command.

`VIEW_REQUIREMENT` is the requirement to view this icon.

`REQUIREMENT` is the requirement to use this icon. Note, if you can't see the icon you can't use it.

`SHOW_REQUIREMENT` if true, will display requirement. Default is false.

`REWARD` is the reward for this icon.

`REWARD_MESSAGE` is message added in top of rewards information.

`SHOW_REWARD` if true, will display reward. Default is false.

`RANDOM` is maximum value of random, if not 0, will randomize the data value.

`NO_REQUIREMENT` is message's path sent if you click but don't have requirement for.

<details>
<summary>Example</summary>

```
 ...
  TYPE: EXTENDED
  SHOW_REQUIREMENT: false
  SHOW_REWARD: false
  REQUIREMENT:
    1:
     TYPE: CURRENCY
     ID: 1
     KEEP: false
     AMOUNT: 500
  REWARD: 
    1:
     TYPE: CURRENCY
     ID: 2
     KEEP: false
     AMOUNT: 1
  CLOSE: false
  MOVE: false
  IS_STATIC: false
  NAME_PATH: MENU.ECHANGE.12.NAME
  LORE_PATH: 
  - FORMAT.SPACE
  - MENU.ECHANGE.12.LORE
  - FORMAT.SPACE
  ITEM: 
   MATERIAL: diamond
```

</details>

### `TITLE`

This icon allow you to display title.

`ID` this is the title's id, log if invalid.

<details>
<summary>Example</summary>

```
 ...
  TYPE: TITLE
  ID: 1
```

</details>

</details>