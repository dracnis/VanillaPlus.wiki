The most powerful permission system ever created, you can edit all requirement, basic plugin check for player permission, that's mean each time you try some action, plugin will read all your permission to check if you have required one.

Furthermore, in basic plugin you can't edit permission moreover, on the basic plugins you can not edit the permissions thus creating them unnecessarily. All permissions that all players have are useless and slow down the server. With this system you can make the actions allowed by all players lack of verification.

Finally, the requirements are not necessarily permissions and are compatible with logical expressions.

## First step

If you don't need complex requirement or want use only permission you only need to know this.

In your `Requirement.yml` file you have `REQUIREMENT_LIST`, in this node you can create alias for requirement like this :

```
...
 #This is your alias
 ADMIN: # Your requirement here
```
Since we use easy requirement system for now this is more precise :

```
...
 ADMIN: "group.admin"
```

With this, every time you want allow admin to use something you just need to do right `ADMIN` as requirement, it gonna check if you have the `group.admin` permission, it's useful because if you want change permission for `ADMIN` you don't need to replace it everywhere.

But you could do simplest than this, you can write `group.admin` each time instead of `ADMIN` since `ADMIN` is an alias for `group.admin`

Note if you write this : `ADMIN: minecraft.command.teleport` `ADMIN` will be the alias of `minecraft.command.teleport`.

## Little further

Still here ? Nice, if you want you can use logical expression for requirement.

If you have this:

```
REQUIREMENT_LIST:
 ADMIN: "group.admin"
 FONDA: "group.fonda"
 MODO: "group.modo"
 PREMIUM: "group.premium"
 DEV: "group.dev"
```

And you want add a requirement to check if player is in staff group, you can add a `staff` permission to each group or create a `STAFF` alias like this :

```
...
 STAFF: ADMIN || FONDA || MODO || DEV
```
What I recommend is if you have lot of group to test or lot of permission in each group, it's better to add the `staff` permission in each group, but if you improved you permission with this plugin you can do like this.

Note: In logical expression you can use only already declared alias otherwise it'll be considered as a vanilla permission.

Example:

```
 ADMIN: "group.admin"
 FONDA: "group.fonda"
 MODO: "group.modo"
 PREMIUM: "group.premium"
 STAFF: ADMIN || FONDA || MODO || DEV
 DEV: "group.dev"
```
Gonna try of you have `group.admin` permission or `group.fonda` premission or `group.modo` permission or `dev` permission since `DEV` isn't already declared.

## Simple requirement

Still here ?

Yeah I called this "Simple requirement" but they aren't easy for everyone.

**First of all, what's simple requirement ?**

Good question, the simple requirement are requirement you can configure except for the display. Like `NICK`, so you can always use `NICK` as alias to try if player is nicknamed or not. As example you can see on `config.yml` this line :

```
MESSAGE_REQUIREMENT: PREMIUM && !NICK
```
That mean if you're premium and aren't nicknamed,  server will display you joined.


<details> 
  <summary>Type list</summary>

### `BLOCK` ( Powered )

Will try if player is blocking.

### `FALL` ( Powered )

Will try if player fall.

### `NICK` ( Free )

Will try if player is nicknamed.

### `PICKUP` ( Powered )

Will try if player can pickup items ( plugin can edit it or game mode 3 ).

### `SLEEP` ( Powered )

Will try if player is sleeping.

### `SNEAK` ( Powered )

Will try if player is sneak.

### `SPRINT` ( Powered )

Will try if player sprint.

</details>

******

Take back your `Requirement.yml` file, you should see `SETTINGS` and `SIMPLE_REQUIREMENT_LIST`, now just take `SIMPLE_REQUIREMENT_LIST` will go back on `SETTINGS` later.

Each node represent a simple requirement with message component's path as value, this message component will be used if you want display the requirement with this, like in achievement icon but we'll go back later, and have `%state%` as placeholder.

Now look in `SETTINGS`, you have `OWN` and `LACK` for message component's path, the `%state%` will be replaced by `OWN` value if you have the requirement otherwise by `LACK` value.

`PERMISSION` is format for permission requirement with `%state%` for the state and `%permission%` for the name of the permission.

`AND` is format for AND requirement with `%state%` for the state, `%and1%` for the first requirement and  `%and2%` for the second requirement.

`OR` is format for OR requirement with `%state%` for the state, `%or1%` for the first requirement and  `%or2%` for the second requirement.

`NOT` is format for NOT requirement with `%state%` for the state, `%not%` for the requirement.

## IRequirement

All requirement have zero or more IRequirement, each Irequirement have they own placeholder for format and they own configuration.

Note for smaller explanation, all IRequirement in this list have :

`FORMAT` is message component's path for the format.

**PlaceHolder**

`%state%` for the current state.

<details> 
  <summary>Type list</summary>

* [Currency](https://github.com/dracnis/VanillaPlus/wiki/Requirement#currency--free-)
* [Item](https://github.com/dracnis/VanillaPlus/wiki/Requirement#item--powered-)
* [Item Extra](https://github.com/dracnis/VanillaPlus/wiki/Requirement#item_extra--powered-)
* [Lang](https://github.com/dracnis/VanillaPlus/wiki/Requirement#lang--powered-)
* [Level](https://github.com/dracnis/VanillaPlus/wiki/Requirement#level--powered-)
* [Random](https://github.com/dracnis/VanillaPlus/wiki/Requirement#random--powered-)
* [Session Stat](https://github.com/dracnis/VanillaPlus/wiki/Requirement#session_stat--powered-)
* [Slot](https://github.com/dracnis/VanillaPlus/wiki/Requirement#slot--powered-)
* [Stat](https://github.com/dracnis/VanillaPlus/wiki/Requirement#stat--free-)
* [Title](https://github.com/dracnis/VanillaPlus/wiki/Requirement#title--free-)
* [Title Amount](https://github.com/dracnis/VanillaPlus/wiki/Requirement#title_amount--powered-)
* [Title Current](https://github.com/dracnis/VanillaPlus/wiki/Requirement#title_current--powered-)

## `CURRENCY` ( Free )

This allow you require some money.

`ID` is the currency id.

`KEEP` if true just require some money, if false will take you money each time you perform action.

`AMOUNT` the amount of money required, if less than 0 `KEEP` is always true.

**PlaceHolder**

`%current%` show you current amount of this currency.

`%current_form%` show you current amount of this currency formatted.

`%required%` show required amount.

`%required_form%` show you required amount formatted.


<details> 
  <summary>Example</summary>

```
...
 TYPE: CURRENCY
 ID: 1
 KEEP: false
 AMOUNT: 10000
 #I put '1' because I don't use same message if we keep or not but fell free to use message component's path you want.
 FORMAT: FORMAT.CURRENCY.1
```
</details>

## `ITEM` ( Powered )

This allow you require some item.

`MATERIAL` is the item material required.

`NAME_PATH` is message component's path, allow you to translate name on format.

`KEEP` if true just require some item, if false will take you item each time you perform action.

`META` if true special item can be used ( like renamed, enchanted, ... ).

`AMOUNT` the amount of item required.

`DATA` the item's data, if -1 data are ignored.

**PlaceHolder**

`%current%` show you current amount of this item.

`%required%` show required amount.

`%name%` show item name translated.


<details> 
  <summary>Example</summary>

```
...
 TYPE: ITEM
 MATERIAL: wool
 NAME_PATH: MATERIAL.WOOL
 KEEP: false
 META: false
 AMOUNT: 64
 DATA: -1
 #I put '1' because I don't use same message if we keep or not but fell free to use message component's path you want.
 FORMAT: FORMAT.ITEM.1
```
</details>

## `ITEM_EXTRA` ( Powered )

This allow you require some item.

`EXTRA` is the `EXTRA_TYPE` required in item nbt.

`NAME_PATH` is message component's path, allow you to translate name on format.

`KEEP` if true just require some item, if false will take you item each time you perform action.

`AMOUNT` the amount of item required.

**PlaceHolder**

`%current%` show you current amount of this item.

`%required%` show required amount.

`%name%` show item name translated.

<details> 
  <summary>Example</summary>

```
...
 TYPE: ITEM_EXTRA
 EXTRA: "olddiamond"
 NAME_PATH: MATERIAL.olddiamond
 KEEP: false
 AMOUNT: 8
 #I put '1' because I don't use same message if we keep or not but fell free to use message component's path you want.
 FORMAT: FORMAT.ITEM_EXTRA.1
```
</details>

## `LANG` ( Powered )

This allow you require a specific server language.

`LANG` is the language code required.

**PlaceHolder**

`%lang%` name of language in his own language ( français, english, ... ) .

<details> 
  <summary>Example</summary>

```
...
 TYPE: LANG
 LANG: fr_FR
 FORMAT: FORMAT.LANG
```
</details>

## `LEVEL` ( Powered )

This'll check if your current title is same as required.

`AMOUNT` is the amount of level required.

`KEEP` if true just require some level, if false will take you level each time you perform action.

**PlaceHolder**

`%current%` show you current amount of this stat.

`%required%` show required amount.

<details> 
  <summary>Example</summary>

```
...
 TYPE: LEVEL
 ID: 1
 KEEP: true
 AMOUNT: 255
 FORMAT: FORMAT.LEVEL.1
```
</details>

## `RANDOM` ( Powered )

This allow add some random on your requirement.

`RANDOM` is the max value of this random.

`AMOUNT` is the minimum value required. You have `AMOUNT`/`RANDOM` chance to have this requirement.

**PlaceHolder**

`%min%` represent `AMOUNT` field.

`%max%` represent `RANDOM` field.

`%percent%` represent percent of success.

<details> 
  <summary>Example</summary>

```
...
 TYPE: RANDOM
 RANDOM: 200
 AMOUNT: 99
 FORMAT: FORMAT.RANDOM
```
</details>

## `SESSION_STAT` ( Powered )

This'll check if your session stat is enough. The session stat is your state since your load, can change if you edit `KEEP_IN_MEMORY` in `config.yml`.

`ID` is the stat's id.

`AMOUNT` is the minimum value required. 

`KEEP` if true just require the stat, if false will take you stat each time you perform action.

`NAME_PATH` is message component's path, allow you to translate name on format.

**PlaceHolder**

`%name%` will be replaced by `NAME_PATH`'s value.

`%current%` show you current amount of this session stat.

`%required%` show required amount.

<details> 
  <summary>Example</summary>

```
...
 TYPE: SESSION_STAT
 ID: 1
 AMOUNT: 12354 # Why not ?
 KEEP: true
 NAME_PATH: STAT.1
 FORMAT: FORMAT.SESSION_STAT.1
```
</details>

## `SLOT` ( Powered )

This'll check if you have enough free slot in your inventory.

`AMOUNT` is the minimum amount required. 

**PlaceHolder**

`%current%` show you current amount of free slot.

`%required%` show required amount.

<details> 
  <summary>Example</summary>

```
...
 TYPE: SLOT
 AMOUNT: 2
 FORMAT: FORMAT.SLOT
```
</details>

## `STAT` ( Free )

This'll check if your stat is enough.

`ID` is the stat's id.

`AMOUNT` is the minimum value required. 

`KEEP` if true just require the stat, if false will take you stat each time you perform action.

`RESET` if `KEEP` is true this one can't otherwise if this one is true will reset the stat each time you perform action.

`NAME_PATH` is message component's path, allow you to translate name on format.

**PlaceHolder**

`%name%` will be replaced by `NAME_PATH`'s value.

`%current%` show you current amount of this stat.

`%required%` show required amount.

<details> 
  <summary>Example</summary>

```
...
 TYPE: STAT
 ID: 1
 AMOUNT: 12354 # Why not ?
 KEEP: false
 RESET: true
 NAME_PATH: STAT.1
 FORMAT: FORMAT.STAT.1
```
</details>

## `TITLE` ( Free )

This'll check if you have a specific title.

`ID` is the title's id.

`KEEP` if true just require the title, if false will take you title each time you perform action.

**PlaceHolder**

`%name%` will be replaced by title's name.

<details> 
  <summary>Example</summary>

```
...
 TYPE: TITLE
 ID: 1
 KEEP: true
 FORMAT: FORMAT.TITLE.1
```
</details>

## `TITLE_AMOUNT` ( Powered )

This'll check if you have enough title.

`LEVEL` is the title level required, see title page for more information. If set to 0 count all title.

`AMOUNT` is the amount of title required.

**PlaceHolder**

`%current%` show you current amount of this stat.

`%required%` show required amount.

<details> 
  <summary>Example</summary>

```
...
 TYPE: TITLE_AMOUNT
 LEVEL: 4
 AMOUNT: 2
 FORMAT: FORMAT.TITLE_AMOUNT
```
</details>

## `TITLE_CURRENT` ( Powered )

This'll check if your current title is same as required.

`ID` is the title's id.

`KEEP` if true just require the title, if false will take you title each time you perform action.

**PlaceHolder**

`%name%` will be replaced by title's name.

<details> 
  <summary>Example</summary>

```
...
 TYPE: TITLE_CURRENT
 ID: 1
 KEEP: true
 FORMAT: FORMAT.TITLE_CURRENT.1
```
</details>

</details>

## Complex requirement

Now you know all the basics, you can create complex requirement. To do this you need create node of IRequirement, you also can use simple requirement.

You can add a `RULE` node to apply some logical expression with nodes as key or alias of already created Requirement, if not set will require all IRequirement in this requirement.

Example :

```
REQUIREMENT_LIST:
 PREMIUM: "group.premium"
 WHITELIST:
  whl:
   TYPE: CURRENCY
   ID: 2
   KEEP: false
   AMOUNT: 1
   FORMAT: FORMAT.CURRENCY.1
  coin:
   TYPE: CURRENCY
   ID: 1
   KEEP: false
   AMOUNT: 2000
   FORMAT: FORMAT.CURRENCY.1
  ADMIN: "group.premium"
  RULE: ADMIN || ( whl && ( PREMIUM || coin ) )
```

Note, if your `ADMIN`, since it is the first requirement and it may be the only, you'll not lose currency. Otherwise if you're `PREMIUM` you'll not pay for coin but still pay for white-list.