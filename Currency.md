Here is the configuration of currency. You can create as many currency as required.

This is inside your `Currency.yml` file.

## `SETTINGS`

Here are the settings for currency. This is under settings section.

```
SETTINGS:
 ...
```

`INVALID_AMOUNT` is message's path for invalid amount. ( Like negative or zero. ) `%amount%` for input amount and %step% for the step amount.

`LOCKED` is message's path for locked currency. ( If you're not allowed to pay. ) Use `%currency%` for currency name.

`SELF` is message's path if you try to pay yourself.

`POOR` is message's path if you don't have enough money. Use `%currency%` for currency name.

`POOR_PLAYER` is message's path if player don't have enough money. Only if currency use server. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`POOR_SERVER` is message's path if server don't have enough money. Only if currency use server. Use `%currency%` for currency name.

`RICH` is message's path if you can't get more of this currency. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`RICH_SERVER` is message's path if server don't have enough money. Only if currency use server. Use `%currency%` for currency name.

`RICH_PLAYER` is message's path if receiver can't get more of this currency. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`WIN` is message's path if you win money. Use `%currency%` for currency name and `%value%` for currency amount formatted.

`LOSE` is message's path if you lose money. Use `%currency%` for currency name and `%value%` for currency amount formatted.

`SENT` is message's path if you send money to other player. Use `%currency%` for currency name, `%value%` for currency amount formatted and `receiver` as [tag] for receiver's placeholders.

`RECEIVED` is message's path if you receive money from other player. Use `%currency%` for currency name, `%value%` for currency amount formatted and `sender` as [tag] for receiver's placeholders.

`STORAGE` is the storage used for currency.

<details>
<summary>Example</summary>

```
SETTINGS:
 INVALID_AMOUNT: CURRENCY.INVALID_AMOUNT
 LOCKED: CURRENCY.LOCKED
 SELF: CURRENCY.SELF
 POOR: CURRENCY.POOR
 POOR_PLAYER: POOR_PLAYER
 POOR_SERVER: CURRENCY.POOR_SERVER
 RICH: CURRENCY.RICH
 RICH_SERVER: CURRENCY.RICH_SERVER
 RICH_PLAYER: CURRENCY.RICH_PLAYER
 LOSE: CURRENCY.LOSE
 SENT: CURRENCY.SENT
 RECEIVED: CURRENCY.RECEIVED
 STORAGE: Main
```
</details>

## `CURRENCY_LIST`

Here you can create your currency. This is under currency list section.

```
CURRENCY_LIST:
 ...
```

Each currency are created like this :

The node is the id of the currency, it's a number. Note, for faster save each missing number will be added to the storage table. If you have lower than 1 or bigger than 32,767 the node will be ignored. ( I think 32,767 currency in a server is large enough ).

`NAME` is message component path of currency name.

`SINGLE` is message component path of currency name when single.

`ALIAS` is string alias, used for command.

`FORMAT_TYPE` is number format type. ( 0 is german, 1 is english, otherwise it's french )

`FORMAT` is pattern format. ( see [here](https://docs.oracle.com/javase/tutorial/i18n/format/decimalFormat.html) for more information. ) By default it's ###,###.###, with german type will write number like this : 121.100,14 else if english will be displayed like this : 121,100.14 and in french will be displayed like this 121 100,14

`MIN` is the minimum value of this currency, by default it's 0 ( note if minimum value is bigger than 0, the default value will be this one. )

`STEP` is the step amount. Can't be lower than 0,001. ( Transfert amount, `MIN` and `MAX` amount must be a multiple of this value. )

`MAX` is the maximum value of this currency. Note, this isn't the max value you could have, just the max value you can win.

`ALLOW_PAY` if true, player can pay each other.

`USE_SERVER` if true, currency limit is the server amount.


<details>
<summary>Example</summary>

```
CURRENCY_LIST:
 1:
  NAME: CURRENCY.1.NAME
  SINGLE: CURRENCY.1.SINGLE
  ALIAS: Coin
  FORMAT_TYPE: 1
  FORMAT: "###,###.###"
  MIN: 0
  MAX: 9999999999.999
  ALLOW_PAY: true
  USE_SERVER: false
 2:
  NAME: CURRENCY.2.NAME
  SINGLE: CURRENCY.2.SINGLE
  ALIAS: LegendaryCoin
  FORMAT_TYPE: 1
  FORMAT: "###,###"
  MIN: 0
  MAX: 9999999999
  STEP: 1
  ALLOW_PAY: true
  USE_SERVER: false
```
</details>