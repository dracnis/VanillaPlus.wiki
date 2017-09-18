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
 0:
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

`USAGE` is message component's path, used in /help or when fail command.

`REQUIREMENT` is a requirement, needed to execute the command, if not set will not require anything.

`TAKE_REQUIREMENT` is a boolean default true, if true will take requirement after perform the command otherwise will only require the requirement. Note, for server performance set it to false when you don't have requirement who take something.

`NO_REQUIREMENT` this message will be sent if you don't have requirement to perform this command. Note if not set will send `SETTINGS.NO_REQUIREMENT` value.

`ALIASES` is a list of value used as alias for this command.

<details>
<summary>Type list</summary>

### `CHANNEL_SET`

This command allow you to edit your channel's settings.

Usage : <label> [player]

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because settings don't changed. Use `sender` as [tag] for sender's placeholder.

`OTHER_REQUIREMENT` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because other player settings don't changed, 'receiver' for receiver placeholder.

`ALREADY_TO`is message's path of message sent to receiver as result if command interrupted because other player settings don't changed, use `sender` as [tag] for sender's placeholder.

`CHANNEL` the id of channel, log if invalid.

`SWITCH` default false, if true next nodes are useless, you'll switch your channel status ( join if not in otherwise leave )

`LEAVE` default false, if true next nodes are useless, you'll leave the channel.

`JOIN` default false, if true, you'll join the channel.

`SET` default false, if true you'll talk in this channel.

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
  OTHER_REQUIREMENT: ADMIN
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

Usage : <label> <message>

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

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder and %message% for sender's message. Note, settlement message still display that's why I don't use this message. You can use `%currency%` to get the amount formatted.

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
  CURRENCY: coin
```

</details>

### `CURRENCY_SET`

This command allow you to set, give or remove money to player.

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder and %message% for sender's message. You can use `%currency%` to get the amount formatted.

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
  CURRENCY: coin
  SET: false
  REMOVE: false
```

</details>

### `GAMEMODE`

This command allow you to change gamemode.

Usage : <label> [player]

`SUCCESS` is message's path of message sent if command success. Use `sender` as [tag] for sender's placeholder.

`ALREADY` is message's path of message sent if command interrupted because gamemode don't changed. Use `sender` as [tag] for sender's placeholder.

`OTHER_REQUIREMENT` Requirement to use this command on other player. In addition of `REQUIREMENT`.

`SUCCESS_OTHER` is message's path of message sent to sender if command success as result if successfully executed to other player, use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO` is message's path of message sent to receiver as result if successfully executed to other player, use `sender` as [tag] for sender's placeholder.

`ALREADY_OTHER` is message's path of message sent to sender if command interrupted because receiver gamemode don't changed, 'receiver' for receiver placeholder.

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

</details>