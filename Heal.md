This plugin allow you to create heal, in other word you can configure all heal node as wanted.

Each types of heal have the following nodes :

`AMOUNT` is the amount of hp, it's a double so can be 1,123431234.

## `BASE` ( Free )

Is the default heal, will heal you.

This type don't have other nodes.

<details><summary>Example</summary>

```
...
 TYPE: BASE
 AMOUNT: 5
```

</details>

## `BUILDUP` ( Powered )

Will increase your maximum amount of life.

`MAX` is the maximum of hp you can have ( to avoid to big value )

`FILL` is true will heal you

<details><summary>Example</summary>

```
...
 TYPE: BUILDUP
 AMOUNT: 5
```

</details>

## `REGEN` ( Powered )

Will increase your maximum amount of life. Note, here amount is the amount in second.

`ADD` is true will add amount to current effect if already have regeneration.

Have all node of potion effect except `TYPE` and `DURATION`.

<details><summary>Example</summary>

```
...
 TYPE: REGEN
 AMOUNT: 5
 LEVEL: 2
```

</details>