Well, another new thing added by this plugin, you can edit your command, each command are configurable, I already hear lazy people saying : "To many thing to configure it's too long and useless."

Yes it's really long and complex to have a good server, but at least you can have your own server, not same as many other.

Do you know what ? This is inside your `Command.yml` file.

## `SETTINGS`

And yes this this for commands settings and is  under settings section.

```
SETTINGS:
 ...
```

`TOP_HELP` this is the top part of help message, with `%command%` as replacement for the command used, `%page%` for the current page and `%page_max%` for the max page amount.

`HELP` this is the format part of help message, with `%usage%` as replacement for the command usage, `%description%` for the command's description.

`NO_REQUIREMENT` this is the default message if player don't have requirement.

`TO_REMOVE` is the list of command you want remove from minecraft or other plugin.

## `ALIASES_LIST`

Here is command aliases usable with item. To work you need to add `cmd` in extra item with the alias id as value.

Note, the id should not be 0.

Each alias are created like command but have some other fields.

`CONSUME` default false, if true you'll consume the item when running command.

`CANCEL` default true, should cancel your action with item ? ( Can prevent left click to break block )

<details>
<summary>Example</summary>

```
ALIASES_LIST:
 1:
  TYPE: "MENU_OPEN"
  MENU: "main"
  CONSUME: false
  CANCEL: true
```

</details>

## `COMMAND_LIST`

I know you know what I gonna say, here you can create your commands. This is under command list section.

```
COMMAND_LIST:
 ...
```

The node name is the name of the command.

Each command have those node :

`DESCRIPTION` is message component's path, used in /help.

`USAGE` is message component's path, used in /help or when fail command. Use `%label%` for command name.

`REQUIREMENT` is a requirement, needed to execute the command, if not set will not require anything.

`TAKE_REQUIREMENT` is a boolean default true, if true will take requirement after perform the command otherwise will only require the requirement. Note, for server performance set it to false when you don't have requirement who take something.

`NO_REQUIREMENT` this message will be sent if you don't have requirement to perform this command. Note if not set will send `SETTINGS.NO_REQUIREMENT` value.

`ALIASES` is a list of value used as alias for this command.

<details>
<summary>Type list</summary>

* [Channel set](https://github.com/dracnis/VanillaPlus/wiki/Command#channel_set)
* [Channel state](https://github.com/dracnis/VanillaPlus/wiki/Command#channel_state)
* [Channel talk](https://github.com/dracnis/VanillaPlus/wiki/Command#channel_talk)
* [Currency pay](https://github.com/dracnis/VanillaPlus/wiki/Command#currency_pay)
* [Currency set](https://github.com/dracnis/VanillaPlus/wiki/Command#currency_set)
* [Gamemode](https://github.com/dracnis/VanillaPlus/wiki/Command#gamemode)
* [Language](https://github.com/dracnis/VanillaPlus/wiki/Command#lang)
* [Menu open](https://github.com/dracnis/VanillaPlus/wiki/Command#menu_open)
* [Message send](https://github.com/dracnis/VanillaPlus/wiki/Command#message_send)
* [Message private](https://github.com/dracnis/VanillaPlus/wiki/Command#message_private)
* [Multi](https://github.com/dracnis/VanillaPlus/wiki/Command#multi)
* [Nickname](https://github.com/dracnis/VanillaPlus/wiki/Command#nick)
* [Node](https://github.com/dracnis/VanillaPlus/wiki/Command#node)
* [Op](https://github.com/dracnis/VanillaPlus/wiki/Command#op)
* [Profil](https://github.com/dracnis/VanillaPlus/wiki/Command#profil)
* [Reward](https://github.com/dracnis/VanillaPlus/wiki/Command#reward)
* [Teleport location](https://github.com/dracnis/VanillaPlus/wiki/Command#teleport_location)
* [Teleport player](https://github.com/dracnis/VanillaPlus/wiki/Command#teleport_player)
* [Time](https://github.com/dracnis/VanillaPlus/wiki/Command#tod)

### `CHANNEL_SET`

This command allow you to edit your channel's settings.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because settings don't changed. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because other player settings don't changed. Use `receiver` as [tag] for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver as result if command interrupted because other player settings don't changed, use `sender` as [tag] for sender's placeholder.

`CHANNEL` the id of channel, log if invalid.

`SWITCH` default false, if true next nodes are useless, you'll switch your channel status ( join if not in otherwise leave )

`LEAVE` default false, if true next nodes are useless, you'll leave the channel.

`JOIN` default false, if true, you'll join the channel.

`SET` default false, if true you'll talk in this channel.

If leave or switch is true add those node :

`CANCELED` is message's path of message sent if command interrupted because can't leave current channel ( channel where we talk ). Use `sender` as [tag] for sender's placeholder.

`CANCELED_OTHER` is message's path of message sent to sender if command interrupted because other player can't leave current channel ( channel where we talk ). Use `sender` as [tag] for sender's placeholder.

`CANCELED_TO` is message's path of message sent to receiver if command interrupted because other player can't leave current channel ( channel where we talk ). Use `sender` as [tag] for sender's placeholder.

Note, if you join a channel that only mean you can hear in this channel. If `SWITCH`, `LEAVE`, `JOIN` and `SET` are false will log an error.

<details>
<summary>Example</summary>

```
...
 channelstaff:
  TYPE: CHANNEL_SET
  DESCRIPTION: COMMAND.CHANNELSTAFF.DESCRIPTION
  USAGE: COMMAND.CHANNELSTAFF.USAGE
  REQUIREMENT: STAFF
  TAKE_REQUIREMENT: false
  ALIASES:
   - chnlstf
  SUCCESS: COMMAND.CHANNELSTAFF.SUCCESS
  ALREADY: COMMAND.CHANNELSTAFF.ALREADY
  REQUIREMENT_OTHER: ADMIN
  SUCCESS_OTHER: COMMAND.CHANNELSTAFF.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.CHANNELSTAFF.SUCCESS_TO
  ALREADY_OTHER: COMMAND.CHANNELSTAFF.ALREADY_OTHER
  ALREADY_TO: COMMAND.CHANNELSTAFF.ALREADY_TO
  CHANNEL: STAFF
  SWITCH: false
  LEAVE: false
  JOIN: true
  SET: true
```

</details>

### `CHANNEL_STATE`

This command allow you to edit your channel's settings.

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because settings don't changed. Use `sender` as [tag] for sender's placeholder.

`CHANNEL` the id of channel, log if invalid.

`SWITCH_IN` default false, if true will switch if can talk in or not.

`SWITCH_OUT` default false, if true will switch if can talk out or not.

`MUTE_IN` default false, if true will mute the channel in. If `SWITCH_IN` is true this node is useless.

`UNMUTE_IN` default false, if true will unmute the channel in.  If `SWITCH_IN` or `MUTE_IN` is true this node is useless.

`MUTE_OUT` default false, if true will mute the channel out. If `SWITCH_OUT` is true this node is useless.

`UNMUTE_OUT` default false, if true will unmute the channel out.  If `SWITCH_OUT` or `MUTE_OUT` is true this node is useless.

<details>
<summary>Example</summary>

```
...
 mute:
  TYPE: CHANNEL_STATE
  CHANNEL: GOLBAL
  DESCRIPTION: COMMAND.MUTE.DESCRIPTION
  USAGE: COMMAND.MUTE.USAGE
  REQUIREMENT: STAFF
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.MUTE.SUCCESS
  ALREADY: COMMAND.MUTE.ALREADY
  MUTE_IN: true
```

</details>

### `CHANNEL_TALK`

This command allow you to send message inside a channel ( like in /helpop ).

Usage : `<label> <message>`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder and %message% for sender's message.

`CHANNEL` the id of channel, log if invalid.

<details>
<summary>Example</summary>

```
...
 helpop:
  TYPE: CHANNEL_TALK
  DESCRIPTION: COMMAND.HELPOP.DESCRIPTION
  USAGE: COMMAND.HELPOP.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.HELPOP.SUCCESS
  MUTE_IN: true
  CHANNEL: STAFF
```

</details>

### `CURRENCY_PAY`

This command allow you to pay other player.

Usage : `<label> <receiver> <amount> [currency's alias]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder, `%amount%` for the amount formatted and `%currency%` for the currency name.
Note, settlement message still display that's why I don't use this message.

`CURRENCY` the id of currency, log if invalid, used if currency not specified.

<details>
<summary>Example</summary>

```
...
 pay:
  TYPE: CURRENCY_PAY
  DESCRIPTION: COMMAND.PAY.DESCRIPTION
  USAGE: COMMAND.PAY.USAGE
  TAKE_REQUIREMENT: false
  #SUCCESS: COMMAND.PAY.SUCCESS
  CURRENCY: 1
```

</details>

### `CURRENCY_SET`

This command allow you to set, give or remove money to player.

Usage : `<label> <receiver> <amount> [currency's alias]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder, `%amount%` for the amount formatted and `%currency%` for the currency name.

`ALREADY` is message's path of message sent if `SET` is true and you already have required amount. Use `%amount%` for the amount formatted and `%currency%` for the currency name.

`ALREADY_OTHER` is message's path of message sent if `SET` is true and receiver already have required amount. Use `sender` as [tag] for sender's placeholder, `%amount%` for the amount formatted and `%currency%` for the currency name.

`CURRENCY` the id of currency, log if invalid, used if currency not specified.

`SET` if true will define the currency amount to the value specified.

`REMOVE` if `SET` is true this one is useless. If true will remove the value specified otherwise will add it.

<details>
<summary>Example</summary>

```
...
 add:
  TYPE: CURRENCY_SET
  DESCRIPTION: COMMAND.PAY.DESCRIPTION
  USAGE: COMMAND.PAY.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.PAY.SUCCESS
  CURRENCY: 1
  SET: false
  REMOVE: false
```

</details>

### `GAMEMODE`

This command allow you to change gamemode.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because gamemode don't changed. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because receiver gamemode don't changed. Use `receiver` as [tag] for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver if command interrupted because receiver gamemode don't changed, use `sender` as [tag] for sender's placeholder.

`GAMEMODE` the gamemode, log if invalid.

<details>
<summary>Example</summary>

```
...
 creative:
  TYPE: GAMEMODE
  DESCRIPTION: COMMAND.GAMEMODE.DESCRIPTION
  USAGE: COMMAND.GAMEMODE.USAGE
  REQUIREMENT: ADMIN
  ALIASES:
   - 1
   - c
   - cr
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.GAMEMODE.SUCCESS
  ALREADY: COMMAND.GAMEMODE.ALREADY
  SUCCESS_OTHER: COMMAND.GAMEMODE.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.GAMEMODE.SUCCESS_TO
  ALREADY_OTHER: COMMAND.GAMEMODE.ALREADY_OTHER
  ALREADY_TO: COMMAND.GAMEMODE.ALREADY_TO
  GAMEMODE: CREATIVE
```

</details>

### `LANG`

This command allow you to change gamemode.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because lang don't changed. Use `sender` as [tag] for sender's placeholder.

`LANG` lang code, log if invalid.

<details>
<summary>Example</summary>

```
...
 fr:
  TYPE: LANG
  DESCRIPTION: COMMAND.FR.DESCRIPTION
  USAGE: COMMAND.FR.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.FR.SUCCESS
  ALREADY: COMMAND.FR.ALREADY
  LANG: fr_FR
```

</details>

### `MENU_OPEN`

This command allow you to change you name.

Usage : 

* view is false : `<label> [player]`

* view is true: `<label> [player] <player>`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`MENU` is the menu name, log if invalid.

`VIEW` if true will open other player menu.

`CLOSE` if true will close the player's menu ( in inventory ).

**If `CLOSE` is true**

`ALREADY` is message's path of message sent if don't have menu in inventory. Use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if other player don't have menu in inventory, use `receiver` as [tag] for receiver placeholder.

`ALREADY_TO` is message's path of message sent to receiver if other player don't have menu in inventory, use `sender` as [tag] for sender's placeholder.

<details>
<summary>Example</summary>

```
...
 menu:
  TYPE: MENU_OPEN
  DESCRIPTION: COMMAND.MENU.DESCRIPTION
  USAGE: COMMAND.MENU.USAGE
  REQUIREMENT_OTHER: AMDIN
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.MENU.SUCCESS
  SUCCESS_OTHER: COMMAND.MENU.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.MENU.SUCCESS_TO
  MENU: menu
  VIEW: false
```

</details>

### `MESSAGE_SEND`

This command allow you to send configured message.

Usage : `<label> [player]`

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`ALL` if should send message to all player.

`PRIVATE` if should send message to sender only. Note, if private, `MESSAGE` will not be be send to receiver. ( Useful if want get receiver placeholder like /ping )

If `ALL` and `PRIVATE` are false message will be sent in sender channel.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`MESSAGE` message's path of configured message. Use `sender` as [tag] for sender placeholder.

<details>
<summary>Example</summary>

```
...
 rules:
  TYPE: MESSAGE_SEND
  DESCRIPTION: COMMAND.RULES.DESCRIPTION
  USAGE: COMMAND.RULES.USAGE
  REQUIREMENT_OTHER: AMDIN
  TAKE_REQUIREMENT: false
  SUCCESS_OTHER: COMMAND.RULES.SUCCESS_OTHER
  PRIVATE: true
  MESSAGE: COMMAND.RULES.MESSAGE
```

</details>

### `MESSAGE_PRIVATE`

This command allow you to send private message to other player or to console.

Note, you can ans a player even if he have this mp disabled. You can send back two message and have a limit of 30 second.

Usage : `<label> <player> <message>`

`CHANNEL_SPY` if set, is a channel id for spy.

`MESSAGE_SPY` is message path for spy message. Use `sender` as [tag] for sender placeholder, `receiver` as [tag] for receiver placeholder and `%message%` for message.

`BYPASS_CHANNEL_MUTE` if true player will can bypass muted channel even if don't have bypass requirement.

`MESSAGE_FROM` is message path, this message is message received by receiver. Use `sender` as [tag] for sender placeholder, `receiver` as [tag] for receiver placeholder and `%message%` for message.

`MESSAGE_TO` is message path, this message is message received by sender. Use `sender` as [tag] for sender placeholder, `receiver` as [tag] for receiver placeholder and `%message%` for message.

`MESSAGE_TO_LOCKED` is message path, this message is message received by sender if receiver have disabled mp. Use `sender` as [tag] for sender placeholder, `receiver` as [tag] for receiver placeholder and `%message%` for message.

`MIN` is minimum message length.

<details>
<summary>Example</summary>

```
...
 message:
  TYPE: MESSAGE_PRIVATE
  DESCRIPTION: COMMAND.MESSAGE.DESCRIPTION
  USAGE: COMMAND.MESSAGE.USAGE
  ALIASES:
   - msg
  TAKE_REQUIREMENT: false
  CHANNEL_SPY: SPY
  MESSAGE_SPY: COMMAND.MESSAGE.SPY
  BYPASS_CHANNEL_MUTE: false
  MESSAGE_FROM: COMMAND.MESSAGE.MESSAGE_FROM
  MESSAGE_TO: COMMAND.MESSAGE.MESSAGE_TO
  MESSAGE_TO_LOCKED: COMMAND.MESSAGE.MESSAGE_TO_LOCKED
  MIN: 2
```

</details>

### `MULTI`

This command allow you to run multiple commands at once.

Note, you can add args to this command but they'll be used in all sub commands.

Usage : `<label>`

`SUB_LIST` here you can create all sub command you want.

<details>
<summary>Example</summary>

```
...
 spectate:
  SUB_LIST:
   gamemode:
    TYPE: GAMEMODE
    GAMEMODE: spectator
   channel:
    TYPE: CHANNEL_SET
    CHANNEL: SPEC
  DESCRIPTION: COMMAND.SPECTATE.DESCRIPTION
  USAGE: COMMAND.SPECTATE.USAGE
  TAKE_REQUIREMENT: false
  REQUIREMENT: PREMIUM
```

</details>

### `NICK`

This command allow you to change you name.

Usage : `<label> [player] <new name>`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because nickname don't changed. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because receiver nickname don't changed, `receiver` for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver if command interrupted because receiver nickname don't changed, use `sender` as [tag] for sender's placeholder.

`RESET` is message's path of message sent if new name is real name. Use `sender` as [tag] for sender's placeholder.

`RESET_OTHER` is message's path of message sent to sender if new name is real name. Use `receiver` as [tag] for receiver placeholder.

`RESET_TO`is message's path of message sent to receiver if command interrupted because receiver nickname don't changed, use `sender` as [tag] for sender's placeholder.

`COLOR` the requirement to use color in nickname.

`CUSTOM_CHAR` the requirement to use custom char in nickname, if you don't have requirement you'll only can use basic name char.

`PREFIX` if you want impose a prefix to all nickname.

<details>
<summary>Example</summary>

```
...
 nick:
  TYPE: NICK
  DESCRIPTION: COMMAND.NICK.DESCRIPTION
  USAGE: COMMAND.NICK.USAGE
  REQUIREMENT: PREMIUM
  REQUIREMENT_OTHER: AMDIN
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.NICK.SUCCESS
  ALREADY: COMMAND.NICK.ALREADY
  SUCCESS_OTHER: COMMAND.NICK.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.NICK.SUCCESS_TO
  ALREADY_OTHER: COMMAND.NICK.ALREADY_OTHER
  ALREADY_TO: COMMAND.NICK.ALREADY_TO
  RESET: COMMAND.NICK.RESET
  RESET_OTHER: COMMAND.NICK.RESET_OTHER
  RESET_TO: COMMAND.NICK.RESET_TO
  COLOR: ADMIN
  CUSTOM_CHAR: ADMIN
  PREFIX: "Nick_"
```

</details>

### `NODE`

This command allow you to create sub-commands.

Usage : `<label> [arguments]` or `<label> <sub-command> [arguments]`

`NODE_LIST` here you can create all sub command you want.

`DEFAULT` the default command if sub-command isn't found. Can be removed if don't want default command.

<details>
<summary>Example</summary>

```
...
 gamemode:
  TYPE: NODE
  NODE_LIST:
   creative:
    TYPE: GAMEMODE
    DESCRIPTION: COMMAND.GAMEMODE.CREATIVE.DESCRIPTION
    USAGE: COMMAND.GAMEMODE.CREATIVE.USAGE
    ALIASES:
     - 1
     - c
     - cr
    TAKE_REQUIREMENT: false
    SUCCESS: COMMAND.GAMEMODE.CREATIVE.SUCCESS
    ALREADY: COMMAND.GAMEMODE.CREATIVE.ALREADY
    SUCCESS_OTHER: COMMAND.GAMEMODE.CREATIVE.SUCCESS_OTHER
    SUCCESS_TO: COMMAND.GAMEMODE.CREATIVE.SUCCESS_TO
    ALREADY_OTHER: COMMAND.GAMEMODE.CREATIVE.ALREADY_OTHER
    ALREADY_TO: COMMAND.GAMEMODE.CREATIVE.ALREADY_TO
    GAMEMODE: CREATIVE
   survival:
    TYPE: GAMEMODE
    DESCRIPTION: COMMAND.GAMEMODE.SURVIVAL.DESCRIPTION
    USAGE: COMMAND.GAMEMODE.SURVIVAL.USAGE
    ALIASES:
     - 0
     - s
     - sr
    TAKE_REQUIREMENT: false
    SUCCESS: COMMAND.GAMEMODE.SURVIVAL.SUCCESS
    ALREADY: COMMAND.GAMEMODE.SURVIVAL.ALREADY
    SUCCESS_OTHER: COMMAND.GAMEMODE.SURVIVAL.SUCCESS_OTHER
    SUCCESS_TO: COMMAND.GAMEMODE.SURVIVAL.SUCCESS_TO
    ALREADY_OTHER: COMMAND.GAMEMODE.SURVIVAL.ALREADY_OTHER
    ALREADY_TO: COMMAND.GAMEMODE.SURVIVAL.ALREADY_TO
    GAMEMODE: SURVIVAL
   spectator:
    TYPE: GAMEMODE
    DESCRIPTION: COMMAND.GAMEMODE.SURVIVAL.DESCRIPTION
    USAGE: COMMAND.GAMEMODE.SURVIVAL.USAGE
    ALIASES:
     - 3
     - sp
    TAKE_REQUIREMENT: false
    SUCCESS: COMMAND.GAMEMODE.SPECTATOR.SUCCESS
    ALREADY: COMMAND.GAMEMODE.SPECTATOR.ALREADY
    SUCCESS_OTHER: COMMAND.GAMEMODE.SPECTATOR.SUCCESS_OTHER
    SUCCESS_TO: COMMAND.GAMEMODE.SPECTATOR.SUCCESS_TO
    ALREADY_OTHER: COMMAND.GAMEMODE.SPECTATOR.ALREADY_OTHER
    ALREADY_TO: COMMAND.GAMEMODE.SPECTATOR.ALREADY_TO
    GAMEMODE: SPECTATOR
  DESCRIPTION: COMMAND.GAMEMODE.DESCRIPTION
  USAGE: COMMAND.GAMEMODE.USAGE
  TAKE_REQUIREMENT: false
  REQUIREMENT: ADMIN
```

</details>

### `OP`

This command allow you to run command as oped player.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`OP` can be a regular command with `%sender_name%` as sender name like : `give %sender_name% apple 1` or a vanilla plus command.

<details>
<summary>Example</summary>

```
...
 give:
  TYPE: OP
  DESCRIPTION: COMMAND.GIVE.DESCRIPTION
  USAGE: COMMAND.GIVE.USAGE
  REQUIREMENT: STAFF
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.GIVE.SUCCESS
  REQUIREMENT_OTHER: ADMIN
  SUCCESS_OTHER: COMMAND.GIVE.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.GIVE.SUCCESS_TO
  OP: "give %sender_name% " #all other arguments will be added at the end of the command.
```

</details>

### `PROFIL`

This command allow you to edit player settings.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because setting don't changed. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because receiver setting don't changed, 'receiver' for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver if command interrupted because receiver setting don't changed, use `sender` as [tag] for sender's placeholder.

`PLAYER_SETTING` is the player settings, log if invalid.

`SWITCH` if true will switch settings's state.

`ENABLE` if `SWITCH` is true this one is useless otherwise, if will set the setting on his value.

<details>
<summary>Example</summary>

```
...
 disableMp:
  TYPE: PROFIL
  DESCRIPTION: COMMAND.DISABLE_MP.DESCRIPTION
  USAGE: COMMAND.DISABLE_MP.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.DISABLE_MP.SUCCESS
  REQUIREMENT_OTHER: ADMIN
  SUCCESS_OTHER: COMMAND.DISABLE_MP.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.DISABLE_MP.SUCCESS_TO
  ALREADY: COMMAND.DISABLE_MP.ALREADY
  ALREADY_OTHER: COMMAND.DISABLE_MP.ALREADY_OTHER
  ALREADY_TO: COMMAND.DISABLE_MP.ALREADY_TO
  PLAYER_SETTING: MP
```

</details>

### `REWARD`

This command allow you to give rewards.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`REWARD` is the reward node.

`AMOUNT` is the requirement to chose the amount of time give.

<details>
<summary>Example</summary>

```
...
 heal:
  TYPE: REWARD
  DESCRIPTION: COMMAND.REWARD.DESCRIPTION
  USAGE: COMMAND.REWARD.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.REWARD.SUCCESS
  REQUIREMENT: ADMIN
  SUCCESS_OTHER: COMMAND.REWARD.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.REWARD.SUCCESS_TO
  REWARD:
   heal:
    TYPE: HEAL
    HEAL:
     TYPE: BASE
     AMOUNT: 2
```

</details>

### `TELEPORT_LOCATION`

This command allow you to teleport player to specific location.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ONLINE` if true you'll can only teleport online player otherwise you can teleport loaded player. Note, if player don't reconnect while loaded the teleport will not be applied.

`WORLD` is the world's where teleported.

**or**

`LOCATION` is the location where teleported.

If `LOCATION` and `WORLD` not set will send to spawn.

<details>
<summary>Example</summary>

```
...
 spawn:
  TYPE: TELEPORT_LOCATION
  DESCRIPTION: COMMAND.SPAWN.DESCRIPTION
  USAGE: COMMAND.SPAWN.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.SPAWN.SUCCESS
  REQUIREMENT_OTHER: ADMIN
  SUCCESS_OTHER: COMMAND.SPAWN.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.SPAWN.SUCCESS_TO
```

</details>

### `TELEPORT_PLAYER`

This command allow you to teleport to specific player.

Usage : 
if random `<label> [player]`
else `<label> [player] <player destination>`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder and `destination` as [tag] for destination player's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder and `destination` as [tag] for destination player's placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder and `destination` as [tag] for destination player's placeholder.

`ONLINE` if true you'll can only teleport online player / to online player otherwise you can teleport loaded player. Note, if player don't reconnect while loaded the teleport will not be applied.

`RANDOM` if true will teleport to random player.

<details>
<summary>Example</summary>

```
...
 teleport:
  TYPE: TELEPORT_PLAYER
  DESCRIPTION: COMMAND.TELEPORT.DESCRIPTION
  USAGE: COMMAND.TELEPORT.USAGE
  REQUIREMENT: ADMIN
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.TELEPORT.SUCCESS
  SUCCESS_OTHER: COMMAND.TELEPORT.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.TELEPORT.SUCCESS_TO
  ONLINE: true
  RANDOM: false
```

</details>

### `TOD`

This command allow you to edit player time of day.

Usage : `<label> [player]`

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because time don't changed. Use `sender` as [tag] for sender's placeholder.

`REQUIREMENT_OTHER` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because receiver time don't changed, 'receiver' for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver if command interrupted because receiver time don't changed, use `sender` as [tag] for sender's placeholder.

`PLAYER_SETTING` is the player settings, log if invalid.

`RELATIVE` if true add the `VALUE`'s value to receiver's time else will set it to `VALUE`'s value.

`VALUE` minecraft time, if relative is false and value is negative will reset player time.

<details>
<summary>Example</summary>

```
...
 day:
  TYPE: TOD
  DESCRIPTION: COMMAND.DAY.DESCRIPTION
  USAGE: COMMAND.DAY.USAGE
  TAKE_REQUIREMENT: false
  SUCCESS: COMMAND.DAY.SUCCESS
  REQUIREMENT_OTHER: ADMIN
  SUCCESS_OTHER: COMMAND.DAY.SUCCESS_OTHER
  SUCCESS_TO: COMMAND.DAY.SUCCESS_TO
  ALREADY: COMMAND.DAY.ALREADY
  ALREADY_OTHER: COMMAND.DAY.ALREADY_OTHER
  ALREADY_TO: COMMAND.DAY.ALREADY_TO
  RELATIVE: false
  VALUE: 6000
```

</details>

</details>