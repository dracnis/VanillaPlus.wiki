Vanillaplus has a system of collectables, you are not obliged to use it and if you do not intend to use it then you can ignore this file. Otherwise, you can manage your players' statistics, completions, currency and titles.

# Currencies

Let's start with the most common one, the currencies. They are intended to support decimals and to be exchanged between players.

Here you can create an infinite number of currencies but I don't recommend it, firstly because it is not possible to reach such a value, and secondly because your server wouldn't support it either, to make it simple, stay reasonable.

## `CURRENCY_SETTINGS`

Here are the settings for currency. This is under currency settings section.

`INVALID_AMOUNT_MESSAGE` is message's path for invalid amount. ( Like negative or zero. ) `%amount%` for input amount and %step% for the step amount.

`LOCKED_MESSAGE` is message's path for locked currency. ( If you're not allowed to pay. ) Use `%currency%` for currency name.

`LOSE_MESSAGE` is message's path if you lose money. Use `%currency%` for currency name and `%value%` for currency amount formatted.

`POOR_MESSAGE` is message's path if you don't have enough money to pay. Use `%currency%` for currency name.

`POOR_PLAYER_MESSAGE` is message's path if player don't have enough money. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`POOR_SERVER_MESSAGE` is message's path if server don't have enough money. Only if currency use server. Use `%currency%` for currency name.

`RECEIVED_MESSAGE` is message's path if you receive money from other player. Use `%currency%` for currency name, `%value%` for currency amount formatted and `sender` as [tag] for receiver's placeholders.

`RICH_MESSAGE` is message's path if you can't get more of this currency. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`RICH_PLAYER_MESSAGE` is message's path if receiver can't get more of this currency. Use `%currency%` for currency name and `receiver` as [tag] for receiver placeholder.

`RICH_SERVER_MESSAGE` is message's path if server don't have enough money. Only if currency use server. Use `%currency%` for currency name.

`SELF_MESSAGE` is message's path if you try to pay yourself.

`SENT_MESSAGE` is message's path if you send money to other player. Use `%currency%` for currency name, `%value%` for currency amount formatted and `receiver` as [tag] for receiver's placeholders.

`WIN_MESSAGE` is message's path if you win money. Use `%currency%` for currency name and `%value%` for currency amount formatted.

<details>
<summary>Example</summary>

```
CURRENCY_SETTINGS:
 INVALID_AMOUNT_MESSAGE: CURRENCY.INVALID_AMOUNT
 LOCKED_MESSAGE: CURRENCY.LOCKED
 LOSE_MESSAGE: CURRENCY.LOSE
 POOR_MESSAGE: CURRENCY.POOR
 POOR_PLAYER_MESSAGE: POOR_PLAYER
 POOR_SERVER_MESSAGE: CURRENCY.POOR_SERVER
 RECEIVED_MESSAGE: CURRENCY.RECEIVED
 RICH_MESSAGE: CURRENCY.RICH
 RICH_PLAYER_MESSAGE: CURRENCY.RICH_PLAYER
 RICH_SERVER_MESSAGE: CURRENCY.RICH_SERVER
 SELF_MESSAGE: CURRENCY.SELF
 SENT_MESSAGE: CURRENCY.SENT
 WIN_MESSAGE: CURRENCY.WIN
```
</details>

## `CURRENCY_LIST`

Here you can create your currency. This is under currency list section.

```
CURRENCY_LIST:
 ...
```

The name of the node will allow you to choose the different storages you want to use. The suffix for currency is `currency`.

```
CURRENCY_LIST:
 `storage id`:`prefix`:
 ...
```
 
<details>
<summary>Example</summary>

```
CURRENCY_LIST:
 VP_Main:VPPlayer_:
 ...
```

In the example, currencies will be stored using the storage `VP_Main` in the table `VPPlayer_currency`.

</details>

Each currency are created like this :

The node is the id of the currency, it's a number. Note, for faster save each missing number will be added to the storage table, so try don't skip them. If you have a non-number, 0, lower than 1024 or bigger than 1023 the node will be ignored. ( I think 1023 currency in a server is large enough, and if you need more you still can use a second storage ). Negative number won't be saved, they are intended to provide session value.

`ALIAS_ID` is string alias, used for command, requirement and other things.

`NAME_PATH` is message component path of currency name, the default path is `CURRENCY.'ALIAS_ID'.NAME`.

`SINGLE_PATH` is message component path of currency name when single, the default path is `CURRENCY.'ALIAS_ID'.SINGLE`.

`FORMAT_TYPE` is number format type. The default format is 0 ( 0 is german, 1 is english, otherwise it's french ).

`FORMAT` is pattern format. ( see [here](https://docs.oracle.com/javase/tutorial/i18n/format/decimalFormat.html) for more information. ) By default it's ###,###.###, with german type will write number like this : 121.100,14 else if english will be displayed like this : 121,100.14 and in french will be displayed like this 121 100,14

`MIN` is the minimum value of this currency, by default it's 0 ( note if minimum value is bigger than 0, the default value will be this one. The minimum value stored is -9.999.999.999,999 so it is the minimum allowed ).

`STEP` is the step amount. Can't be lower than 0,001 ( the default value ). ( Transfert amount, `MIN` and `MAX` amount must be a multiple of this value. )

`MAX` is the maximum value of this currency ( Note, this isn't the max value you could have, just the max value you can win. The maximum value stored is 9.999.999.999,999 so it is the maximum allowed ).

`ALLOW_PAY` if true, player can pay each other.

`USE_SERVER` if true, currency limit is the server amount, that allow you to limit the amount of this currency.


<details>
<summary>Example</summary>

```
CURRENCY_LIST:
 VP_Main:VPPlayer_:
  1:
   #NAME: CURRENCY.Coin.NAME
   #SINGLE: CURRENCY.Coin.SINGLE
   ALIAS_ID: Coin
   FORMAT_TYPE: 1
   #FORMAT: "###,###.###"
   #MIN: 0
   #MAX: 9999999999.999
   ALLOW_PAY: true
   #USE_SERVER: false
  2:
   #NAME: CURRENCY.LegendaryCoin.NAME
   #SINGLE: CURRENCY.LegendaryCoin.SINGLE
   ALIAS_ID: LegendaryCoin
   FORMAT_TYPE: 1
   #FORMAT: "###,###"
   #MIN: 0
   #MAX: 9999999999
   STEP: 1
   #ALLOW_PAY: false
   #USE_SERVER: false
```
</details>