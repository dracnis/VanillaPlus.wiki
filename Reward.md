This plugin allow you to create some rewards.

## IReward

All reward have zero or more IReward, each IReward have they own placeholder for format and they own configuration.

Note, for smaller explanation, all IReward in this list have :

`FORMAT` is message component's path for the format. Default is `REWARD.` + type, example : for achievements it's `REWARD.ACHIEVEMENT`.

<details>
<summary>Type list</summary>

* [Achievement](https://github.com/dracnis/VanillaPlus/wiki/Reward#achievement--free-)
* [Currency](https://github.com/dracnis/VanillaPlus/wiki/Reward#currency--free-)
* [Damage](https://github.com/dracnis/VanillaPlus/wiki/Reward#damage--free-)
* [Effect](https://github.com/dracnis/VanillaPlus/wiki/Reward#effect--powered-)
* [Heal](https://github.com/dracnis/VanillaPlus/wiki/Reward#heal--free-)
* [Item](https://github.com/dracnis/VanillaPlus/wiki/Reward#item--powered-)
* [Level](https://github.com/dracnis/VanillaPlus/wiki/Reward#level--powered-)
* [Statistic](https://github.com/dracnis/VanillaPlus/wiki/Reward#stat--free-)
* [Title](https://github.com/dracnis/VanillaPlus/wiki/Reward#title--free-)


### `ACHIEVEMENT` ( Free )

`ID` is the achievement id.

**PlaceHolder**

`%name%` is the achievement name.

<details>
<summary>Example</summary>

```
 ...
  TYPE: ACHIEVEMENT
  ID: 1
  FORMAT: REWARD.ACHIEVEMENT
```

</details>

### `CURRENCY` ( Free )

`ID` is the currency id.

`AMOUNT` is the currency amount.

`FORCE` is boolean, if true will give to player even if he's reached the limit.

**PlaceHolder**

`%current%` show you amount.

`%current_form%` show you amount currency formatted.

<details>
<summary>Example</summary>

```
 ...
  TYPE: CURRENCY
  ID: 1
  FORCE: false
  AMOUNT: 100
  FORMAT: REWARD.CURRENCY
```

</details>

### `DAMAGE` ( Free )

`DAMAGE` is the damage.

**PlaceHolder**

`%amount%` the amount you'll be damaged in hp.

`%amount_heart%` the amount you'll be damaged in heart.

<details>
<summary>Example</summary>

```
 ...
  TYPE: DAMAGE
  DAMAGE:
   TYPE: CLASSIC
   AMOUNT: 10
   DAMAGE_TYPE: god
  FORMAT: REWARD.DAMAGE
```

</details>

### `EFFECT` ( Powered )

`EFFECT` is the effect to give.

`NAME_PATH` is the name of effect for translation.

**PlaceHolder**

`%name%` the name defined in `NAME_PATH`.

<details>
<summary>Example</summary>

```
 ...
  TYPE: EFFECT
  EFFECT:
   TYPE: REGENERATION
   DURATION: 120
   LEVEL: 2
   AMBIANT: false
   PARTICLE: false
  NAME_PATH: REWARD.REGENERATION
  FORMAT: REWARD.REGENERATION
```

</details>

### `HEAL` ( Free )

`HEAL` is the heal.

**PlaceHolder**

`%amount%` the amount you'll be healed in hp.

`%amount_heart%` the amount you'll be healed in heart.

<details>
<summary>Example</summary>

```
 ...
  TYPE: HEAL
  HEAL:
   TYPE: BUILDUP
   MAX: 30.0
   AMOUNT: 0.5
   FILL: true
  FORMAT: REWARD.HEAL
```

</details>

### `ITEM` ( Powered )

`ITEM` is the item to give.

`DISPLAY_NAME_PATH` is message component's path of name of item for format.

`NAME_PATH` is message component's path of name of item for translation. Will set the name of give item to this value.

`LORE_PATH` is message component's path of lore of item for translation. Will set the lore of give item to this value.

**PlaceHolder**

`%name%` the name defined in `DISPLAY_NAME_PATH`.

`%amount%` is the amount of item you'll receive.

<details>
<summary>Example</summary>

```
 ...
  TYPE: ITEM
  ITEM:
   MATERIAL: diamond
   AMOUNT: 16
  DISPLAY_NAME_PATH: REWARD.DIAMOND
  FORMAT: REWARD.ITEM
```

</details>

### `LEVEL` ( Powered )

`AMOUNT` is the amount of level you'll win.

**PlaceHolder**

`%amount%` the amount.

<details>
<summary>Example</summary>

```
 ...
  TYPE: LEVEL
  AMOUNT: 1
  FORMAT: REWARD.LEVEL
```

</details>

### `STAT` ( Free )

`ID` is the stat id.

`AMOUNT` is the increase amount.

**PlaceHolder**

`%name%` the name of stat.

`%amount%` is the amount of stat you'll receive.

<details>
<summary>Example</summary>

```
 ...
  TYPE: STAT
  ID: 1
  AMOUNT: 345
  FORMAT: REWARD.STAT
```

</details>

### `TITLE` ( Free )

`ID` is the title id.

**PlaceHolder**

`%name%` the name of stat.

<details>
<summary>Example</summary>

```
 ...
  TYPE: TITLE
  ID: 1
  FORMAT: REWARD.TITLE
```

</details>

</details>

## `REWARD_LIST`

Here you can create your rewards, the node will be the alias of the reward.

Example :

```
REWARD_LIST:
 heal:
  TYPE: HEAL
  HEAL:
   TYPE: BUILDUP
   MAX: 30.0
   AMOUNT: 0.5
   FILL: true
  FORMAT: REWARD.HEAL
```