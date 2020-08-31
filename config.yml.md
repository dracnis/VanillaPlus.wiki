Here you can configure all VanillaPlus settings. Unlike other VanillaPlus files, config.yml does not share its options with other API-enabled plugins. It therefore has all the general API options.

## `CHANNEL_SETTINGS`

Here are the settings for channels.

`DEFAULT` is the id of the default channel, if not set will pickup the first channel created.

`BYPASS_MUTE_REQUIREMENT` is the requirement to bypass channel mute.

<details>
<summary>Example</summary>

```yaml
CHANNEL_SETTINGS:
 BYPASS_MUTE_REQUIREMENT: ADMIN
 DEFAULT: GLOBAL
```
</details>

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

## `VERSUS_SETTINGS`

Here you can configure the settings of versus.

`RESPAWN_TYPE` is the respawn type, can be :
* WORLD_SPAWN, will send player to world spawn when die.
* SERVER_SPAWN, will send player to server spawn when die.
* PLAYER_SPAWN, will send player to his bed spawn if set otherwise will send to server spawn when die.
* SPEC, will set player in spectator gamemode when die.
* CUSTOM, will do nothing, usefull if respawn is managed by another plugin.

`MAX_XP_DROP` this is the maximum of experience to drop when a player die. Default is vanilla value ( 100 ). Nb use -1 to disable limit.

`DROP_RATE` this is the drop rate of experience when a player die, it's a rate so 0.5 is 50% of the player xp or `MAX_XP_DROP` if lower. If not set will use vanilla value ( 7 experience per level ).


### `DEATH_BUILDER`

Here you can configure the base of the death message builder. See [here](https://github.com/dracnis/VanillaPlus/wiki/VPVersus.yml#death_builder) for more information about the other nodes you can put here since it depend on the `TYPE`.

`TYPE` the type of the death message builder.

```yaml
VERSUS_SETTINGS:
 RESPAWN_TYPE: PLAYER_SPAWN
 MAX_XP_DROP: -1
 DROP_RATE: 1
 DEATH_BUILDER:
  TYPE: BASE
  ...
```
## `REQUIREMENT_SETTINGS`

Here you can configure global values for requirements.

`OWN_FORMAT_PATH` is the text returned by `%state%` in requirement format when you have it. Default value is `FORMAT.REQUIREMENT_SETTINGS.OWN`.

`LACK_FORMAT_PATH` is the text returned by `%state%` in requirement format when you don't have it. Default value is `FORMAT.REQUIREMENT_SETTINGS.LACK`.

`PERMISSION_FORMAT_PATH` is the format for permission. Default value is `FORMAT.REQUIREMENT_SETTINGS.PREMISSION`. Placeholders are `%state%` for the state, `%state_color%` for the state color and `%permission%` for the name of the permission.

`AND_FORMAT_PATH` is the format for and requirement. Default value is `FORMAT.REQUIREMENT_SETTINGS.AND`. Placeholders are `%and1%` for the first requirement and `%and2%` for the second requirement.

`NOT_FORMAT_PATH` is the format for not requirement. Default value is `FORMAT.REQUIREMENT_SETTINGS.NOT`. Placeholders is `%not%` for the requirement.

`OR_FORMAT_PATH` is the format for and requirement. Default value is `FORMAT.REQUIREMENT_SETTINGS.OR`. Placeholders are `%or1%` for the first requirement and `%or2%` for the second requirement.

`EMPTY_FORMAT_PATH` is the format for empty requirement ( when always true ). Default value is `FORMAT.REQUIREMENT_SETTINGS.EMPTY`.

`OWN_COLOR` is the text returned by `%state_color%` in requirement format when you have it. Default value is &a.

`LACK_COLOR` is the text returned by `%state_color%` in requirement format when you have it. Default value is &c.

<details>
<summary>Example</summary>

```yaml
REQUIREMENT_SETTINGS:
 OWN_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.OWN
 LACK_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.LACK
 PERMISSION_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.PREMISSION
 AND_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.AND
 NOT_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.NOT
 OR_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.OR
 EMPTY_FORMAT_PATH: FORMAT.REQUIREMENT_SETTINGS.EMPTY
 OWN_COLOR: &a
 LACK_COLOR: &c
```
</details>