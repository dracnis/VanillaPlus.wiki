Another new thing that this plugin add, the titles. The titles can serve as a distinction, players want to have the rarest titles which adds lifespan to your server.

You can make unlockable titles with egg egg, free to you to find out how to create them.

This is inside your `Title.yml` file.

## `SETTINGS`

Here are the settings for the titles. This is under settings section.

```
SETTINGS:
 ...
 
```

### `UNLOCK`

This is the message sent to player when unlock a title.

**PlaceHolder**

`%title_name%` will display the title's name.

`%title_lore%` will display the title's description.

### `PREFIX`

Is the storage's prefix you want use for your table. Result will look like this : `[prefix]title`.

### `STORAGE`

Is the storage you want use for save your titles.

### `ADMIN_USE`

Is the requirement to allow the use of lacking title.

### `USE`

Is the requirement to allow the use of title.

### `SWITCH`

Is the requirement to allow unlocking or locking title.

### `CURRENT`

This is the icon displayed in menu if the `TITLE` icon match your current title. See icon's page for more information.

### `OWNED`

This is the icon displayed in menu if you own the `TITLE` icon's title. See icon's page for more information.

### `UNOWNED`

This is the icon displayed in menu if you don't own the `TITLE` icon's title. See icon's page for more information.

## `TITLE_LIST`

Here you can create your titles. This is under title list section.

```
TITLE_LIST:
 ...
 
```

Each title are created like this :

The node is the id of the title, it's a number. Note, for faster save each missing number will be added to the storage table. If you have lower than 1 or bigger than 32,767 the node will be ignored. ( I think 32,767 titles in a server is large enough ).

`NAME_PATH` is message component's path, link to the name of the title.

`LORE_PATH` is message component's path, link to the description of the title.

`LEVEL` is the rank level from 1 to 127. If not set will be 1.

<details>
 <summary>Example</summary>

```
...
 1:
  NAME_PATH: TITLE.1.NAME
  LORE_PATH: TITLE.1.LORE
  LEVEL: 2
```

</details>