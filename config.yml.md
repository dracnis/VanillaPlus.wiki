Here you can configure all VanillaPlus settings. Unlike other VanillaPlus files, VanillaPlus does not share its options with other API-enabled plugins. It therefore has all the general API options.


## `CURRENCY_SETTINGS`

Here are the settings for currency. This is optional especially if you don't use currencies.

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

```yaml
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

## `STAT_SETTINGS`

Here are the settings for statistics. This is optional especially if you don't use statistics.

`REFRESH_RATE` is the amount in second the stats will be manualy refreshed ( only for vanilla stats for now ). Default value is 90, if value is lower than 1, stats won't be manualy refreshed.

<details>
<summary>Example</summary>

```yaml
STAT_SETTINGS:
 REFRESH_RATE: 90
```
</details>

## `TITLE_SETTINGS`

Here are the settings for titles. This is optional especially if you don't use titles.

`UNLOCK_MESSAGE` : This is the message sent to a player when a he unlock a title. %title_name% will display the title's name. %title_lore% will display the title's lore.

`ADMIN_USE_REQUIREMENT` : This is the requirement for using if unowned.

`USE_REQUIREMENT` : This is the requirement for using if owned.

`SWITCH_REQUIREMENT` : This is the requirement for unlocking / locking your titles.

<details>
<summary>Example</summary>

```yaml
TITLE_SETTINGS:
 UNLOCK_MESSAGE: TITLE.UNLOCK
 ADMIN_USE_REQUIREMENT: ADMIN
 SWITCH_REQUIREMENT: ADMIN
 USE_REQUIREMENT: null
```
</details>

## `ACHIEVEMENT_SETTINGS`

Here are the settings for achievement. This is optional especially if you don't use achievement.

`ACHIEVEMENT_ON_JOIN` : Should try to unlock achievement when player join ? If true will try to unlock every achievement when player join, can be heavy if you have crazy amount of achievement with complexes requirements but most of the time it isn't an issue. Default is false.

Nb : Don't set to true on lobby or server where you have free achievement otherwise every player will unlock them.

`SWITCH_REQUIREMENT` : This is the requirement for unlocking / locking your achievement.

<details>
<summary>Example</summary>

```yaml
ACHIEVEMENT_SETTINGS:
 ACHIEVEMENT_ON_JOIN: false
 SWITCH_REQUIREMENT: ADMIN
```
</details>

## `COMMAND_SETTINGS`

Here you can configure options for commands.

`TOP_HELP_MESSAGE` this is the top part of help message, with `%command%` as replacement for the command used, `%page%` for the current page and `%page_max%` for the max page amount.

`HELP_MESSAGE` this is the format part of help message, with `%usage%` as replacement for the command usage, `%description%` for the command's description.

`NO_REQUIREMENT_MESSAGE` this is the default message if player don't have requirement.

<details>
<summary>Example</summary>

```yaml
COMMAND_SETTINGS:
 TOP_HELP_MESSAGE: COMMAND.TOP_HELP
 HELP_MESSAGE: COMMAND.HELP
 NO_REQUIREMENT_MESSAGE:
  BASE: COMMAND.NO_REQUIREMENT_BASE
  SOUND: COMMAND.NO_REQUIREMENT_SOUND
```
</details>