This plugin allow you to create damage, in other word, you can configure all damage node as wanted.

Each types of heal have the following nodes :

`AMOUNT` is the amount of hp, it's a double so can be 1,123431234.

### `CLASSIC` ( Free )

It's like you took a hit, armor will reduce amount of damage.

`DAMAGE_TYPE` is for versus message, if this damage kill you will display the custom message for this.

<details><summary>Example</summary>

```
...
 TYPE: CLASSIC
 AMOUNT: 10
 DAMAGE_TYPE: hard_training
```

</details>

### `EROSION` ( Powered )

Will reduce your maximum amount of health. Note, persist after death.

`DAMAGE_TYPE` is for versus message, if this damage kill you will display the custom message for this.

`MIN` is the minimum amount of max health you can have with this damage. Note, can't be lower or equal to zero. Your max amount of health will not reduce under this value but you'll still take damage.

<details><summary>Example</summary>

```
...
 TYPE: EROSION
 AMOUNT: 10
 MIN: 0.1
 DAMAGE_TYPE: hard_training
```

</details>

### `LIFE` ( Powered )

Will reduce your life to amount.

This type don't have additional fields.

<details><summary>Example</summary>

```
...
 TYPE: LIFE
 AMOUNT: 10
```

</details>

### `MAGIC` ( Powered )

It's like an damage potion.

`DAMAGE_TYPE` is for versus message, if this damage kill you will display the custom message for this.

<details><summary>Example</summary>

```
...
 TYPE: MAGIC
 AMOUNT: 10
 DAMAGE_TYPE: hard_training
```

</details>

### `POISON` ( Powered )

Will give you poison. Note, here amount is the amount in second.

`ADD` if true will add amount to current effect if already have poison.

Have all node of potion effect except TYPE and DURATION.

<details><summary>Example</summary>

```
...
 TYPE: POISON
 AMOUNT: 10
 LEVEL: 2
```

</details>

### `WITHER` ( Powered )

Will give you wither. Note, here amount is the amount in second.

`DAMAGE_TYPE` is for versus message, if this damage kill you will display the custom message for this.

`ADD` if true will add amount to current effect if already have wither caused by same damage type.

Have all node of potion effect except TYPE and DURATION.

<details><summary>Example</summary>

```
...
 TYPE: WITHER
 AMOUNT: 10
 LEVEL: 2
 DAMAGE_TYPE: jail
```

</details>
