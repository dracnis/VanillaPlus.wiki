You can create menu with this plugin, all menu files must be in `Menu` folder.

## `BASE` ( Free )

This is default type of menu.

### `SETTINGS`

This is under settings section.

```
SETTINGS:
 ...
```

Here you can configure those nodes :

`NAME_PATH` is message component path of menu name. You can use placeholder in this message.

`TYPE` is inventory type, default is `CHEST`, list of possibility are bukkit inventory types. Note, if is `CHEST` will be filled by `FILL` icon created in `Icon.yml`.

`ROWS` if you use a chest you can chose how many rows you have in this chest. Note if bigger than 6, non modded client will see something weird. Allowed between 0 and 12 inclusive. Default's value is `3`.

`REFRESH` in second, how many second should refresh the menu ? ( if bigger than 30 don't refresh )

### `FILL`

This is under fill section.

```
FILL:
 ...
```

Here you can fill lots of slot with icon created in `Icon.yml`.

Node is icon alias and value is list of slot.

<details><summary>Example</summary>

```
FILL:
 PANNEL_7:
  - 1
  - 2
  - 3
  - 4
  - 5
  - 6
  - 7
  - 8
  - 9
  - 10
  - 18
  - 19
  - 27
  - 28
  - 29
  - 30
  - 31
  - 32
  - 33
  - 34
  - 35
```

</details>

Note: Since version 1.0.1 you can configure slots in-line with `;` as separator and `-` for range.
<details><summary>Example</summary>

```
FILL:
 PANNEL_7: "1-10;18;19;27-35"
 BACK_MENU: "36"
```

</details>

### `ACTION`

This is under action section.

```
ACTION:
 ...
```

Here you can configure some command to perform depending of action.

`OPEN` is command performed by player when open the menu.

<details><summary>Example</summary>

```
...
 OPEN:
  TYPE: MESSAGE_SEND
  PRIVATE: true
  MESSAGE: SOUND.CHEST_OPEN
```
</details>

`CLOSE` is command performed by player when close the menu.

<details><summary>Example</summary>

```
...
 CLOSE:
  TYPE: MESSAGE_SEND
  PRIVATE: true
  MESSAGE: SOUND.CHEST_CLOSE
```
</details>

`SWITCH` is command performed by player when open an other menu.

<details><summary>Example</summary>

```
...
 SWITCH:
  TYPE: MESSAGE_SEND
  PRIVATE: true
  MESSAGE: SOUND.CLICK
```
</details>

Note, if you choose to open menu when player close it, player may rage quit :P.

### `ICON_LIST`

This is under icon list section.

```
ICON_LIST:
 ...
```

Here you can configure the icons of the menu.

Node is the slot, slot 0 is in fact slot 999 that mean is when you click out of inventory ( allow you to close when click out of inventory or create easter egg in some inventory ).

## `LINKED` ( Powered )

This menu is created like `BASE` menu, must add `TYPE: LINKED`. Will refresh menu to all player who have this menu open when one player click on `EXTENDED` icon. You can also do something similar by refresh it every second but if this menu isn't clicked each second this type of menu will improve server performance.