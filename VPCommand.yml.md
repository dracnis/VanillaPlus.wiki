Like almost all plugins, this one offers some commands, unlike most plugins, you can configure everything here.

## `COMMAND_SETTINGS`

Let's start with a feature that is in high demand on the forums: deleting certain commands.

Nb : if you reload or restart the server the commands will be back. You should remove commands that won't be used on your server to prevent error and to improve the performances a little.

#### `TO_KEEP`

This first method is quite extreme because it will delete any command not listed or created with the API (since you can choose the commands you create with the API there is no point in deleting them).

<details>
<summary>Example</summary>

```yaml
COMMAND_SETTINGS:
 TO_KEEP:
  - minecraft:fill
  - minecraft:gamerule
  - minecraft:give
  - minecraft:playsound
  - minecraft:scoreboard
  - minecraft:stop
  - bukkit:rl
  - bukkit:timings
  - spigot:restart
  - spigot:tps
```
</details>

#### `TO_REMOVE`

If you only want to delete a few commands and you didn't use the first method, then you can use this one, you can list here all the commands you want to delete from your server.

<details>
<summary>Example</summary>

```yaml
COMMAND_SETTINGS:
 TO_REMOVE:
  - minecraft:achievement
  - achievement
  - minecraft:ban
  - ban
  - minecraft:ban-ip
  - ban-ip
  - minecraft:ban-ip
  - ban-ip
  - minecraft:banlist
  - banlist
  - minecraft:blockdata
  - blockdata
  - minecraft:clear
  - clear
  - minecraft:clone
  - clone
  - minecraft:debug
  - debug
  - minecraft:defaultgamemode
  - defaultgamemode
  - minecraft:deop
  #- deop
  - minecraft:difficulty
  #- difficulty
  - minecraft:effect
  #- effect
  - minecraft:enchant
  #- enchant
  - minecraft:entitydata
  #- entitydata
  #- minecraft:execute
  - execute
  - minecraft:fill
  #- fill
  - minecraft:gamemode
  - gamemode
  - minecraft:gamerule
  #- gamerule
  - minecraft:give
  #- give
  - minecraft:help
  - help
  - minecraft:kick
  - kick
  - minecraft:kill
  - kill
  - minecraft:list
  - list
  - minecraft:me
  - me
  - minecraft:msg
  - msg
  - minecraft:op
  - op
  - minecraft:pardon
  - pardon
  - minecraft:pardon-ip
  - pardon-ip
  #- minecraft:particle
  - particle
  - minecraft:playsound
  #- playsound
  - minecraft:replaceitem
  - replaceitem
  - minecraft:save-all
  - save-all
  - minecraft:save-off
  - save-off
  - minecraft:save-on
  - save-on
  - minecraft:say
  - say
  - minecraft:scoreboard
  #- scoreboard
  - minecraft:seed
  - seed
  - minecraft:setblock
  - setblock
  - minecraft:setidletimeout
  - setidletimeout
  #- minecraft:setworldspawn
  - setworldspawn
  - minecraft:spawnpoint
  - spawnpoint
  - minecraft:spreadplayers
  - spreadplayers
  - minecraft:stats
  - stats
  - minecraft:stop
  #- stop
  - minecraft:summon
  #- summon
  - minecraft:tell
  - tell
  - minecraft:tellraw
  - tellraw
  - minecraft:testfor
  - testfor
  - minecraft:testforblock
  - testforblock
  - minecraft:testforblocks
  - testforblocks
  #- minecraft:time
  - time
  - minecraft:title
  - title
  - minecraft:toggledownfall
  #- toggledownfall
  #- minecraft:tp
  - tp
  - minecraft:trigger
  - trigger
  - minecraft:w
  - w
  - minecraft:weather
  #- weather
  - minecraft:whitelist
  - whitelist
  - minecraft:worldborder
  #- worldborder
  - minecraft:xp
  - xp
  #BUKKIT :
  - bukkit:?
  - "?"
  - bukkit:about
  - about
  - bukkit:help
  - help
  - bukkit:pl
  - pl
  - bukkit:plugins
  - plugins
  - bukkit:reload
  - reload
  - bukkit:rl
  #- rl
  - bukkit:timings
  #- timings
  - bukkit:ver
  - ver
  - bukkit:version
  - version
  #SPIGOT
  - icanhasbukkit
  - spigot:restart
  - restart
  - spigot:tps
  #- tps
```
</details>

Nb : You can also remove one single command doing this : 

```yaml
COMMAND_SETTINGS:
 TO_REMOVE: give
```

You can also use `all` to remove all command.

## `ALIAS_LIST`

Here you can create link commands, these can be executed with items having the nbt `cmd` with the value of the alias to use. ( give book 1 {nbt:menu}

`COMMAND` is the command to use.

`CONSUME` if true will consume the item on use, default is false.

`CANCEL` if true will cancel the clic with the item.

`DAMAGE_AMOUNT` is the amount the item will be damaged. If not set will not damage the item on use else will consume the durability of the item. Nb : if you stack damageable item ( like sword ) once the first one will break because of the command you'll lose only one instead of the stack.


<details>
<summary>Example</summary>

```yaml
ALIAS_LIST:
 menu:
  #CONSUME: true
  #CANCEL: true
  DAMAGE_AMOUNT: 10
  COMMAND:
   TYPE: MENU_OPEN
   MENU: menu
```
</details>

## `COMMAND_LIST`

Here we can create all the commands we'll use on the server.

`NAME` is the command name, if not set will be node value.

`TYPE` is the type of the command you want config. Default is `REQUIREMENT`.

`ALIAS_LIST` is a list of alias for this command.

`DESCRIPTION_PATH` is message component's description used for help, if not set will search `COMMAND.'NAME'.DESCRIPTION`.

`USAGE_PATH` is message component's usage used for help, if not set will search `COMMAND.'NAME'.USAGE`.

`DEFAULT_PATH` is optionnal, these is the default arguments, as message component, used with the command if none have been entered.

`REQUIREMENT` is the requirement to use this command.

`TAKE_REQUIREMENT` if true will take the requirement when command succed, else will only test if player match it.

`NO_REQUIREMENT_MESSAGE` is the message send to player if you don't have requirement to perform this command. Default is in VanillaPlus `config.yml`.


<details>
<summary>Example</summary>

```yaml
COMMAND_LIST:
 message:
  TYPE: MESSAGE_PRIVATE
  #DESCRIPTION_PATH: COMMAND.message.DESCRIPTION
  #USAGE_PATH: COMMAND.message.USAGE
  #REQUIREMENT: null
  #TAKE_REQUIREMENT: false
  ALIAS_LIST:
   - msg
   - mp
   - pm
   - w
  TAKE_REQUIREMENT: false
  CHANNEL_SPY: SPY
  SPY_MESSAGE: COMMAND.message.SPY
  BYPASS_CHANNEL_MUTE: false
  FROM_MESSAGE: 
   BASE: COMMAND.message.MESSAGE_FROM
   SOUND: COMMAND.message.MESSAGE_FROM_SOUND
  TO_MESSAGE: COMMAND.message.MESSAGE_TO
  TO_LOCKED_MESSAGE: COMMAND.message.MESSAGE_TO_LOCKED
  MIN: 2
```
</details>


<details>
<summary>Type list</summary>

### Simple

Many commands implement this functionality, so instead of describing it in each one, they will link to that description. This is the simple command format.

This type of command looks like this : "\<label\> [-GNU] ...".

Arguments are ( see argument ) :
* `SILENT` as boolean gnu `--silent` `-s` : will silent success from the command.
* `SUPER-SILENT` as boolean gnu `super-silent` `S` : will silent all result from the command.

Fields are : 

`TAKE_ONCE` if true will take requirement ( if `TAKE_REQUIREMENT` is also true ) only once even if `VICTIM` return multiples senders.

`SUCCESS_MESSAGE` is message sent to executor when command succed. Use `sender` as [tag] for sender's placeholder.

`CANCELED_MESSAGE` is message sent to executor when command cancel ( when nothing happens ). Use `sender` as [tag] for sender's placeholder.

`ARGUMENT_LIST` is a node to configure aboves arguments ( see arguments ).

### Other

This type extends the `Simple` command and has same base. Many commands implement this functionality, so instead of describing it in each one, they will link to that description. With this type of command you can execute commands for another sender ( player, console, commandblock and any extension from other plugin ).

This type of command looks like this : "\<label\> [-GNU] [victim] ...".

Arguments are ( see argument ) :
* `VICTIM` as optional argument : is fake command executor list.

Fields are : 

`TAKE_ONCE` if true will take requirement ( if `TAKE_REQUIREMENT` is also true ) only once even if `VICTIM` return multiples senders.

`SUCCESS_OTHER_MESSAGE` is message sent to executor when command succed as fake executor ( for each of them ). Use `sender` as [tag] for sender's placeholder and use `receiver` as [tag] for receiver placeholder.

`SUCCESS_TO_MESSAGE` is message sent to fake executor when command succed as fake executor ( for each of them ). Use `sender` as [tag] for sender's placeholder and use `receiver` as [tag] for receiver placeholder.

`CANCELED_OTHER_MESSAGE` is message sent to executor when command cancel as fake executor ( for each of them ). Use `sender` as [tag] for sender's placeholder and use `receiver` as [tag] for receiver placeholder.

`CANCELED_TO_MESSAGE` is message sent to fake executor when command cancel as fake executor ( for each of them ). Use `sender` as [tag] for sender's placeholder and use `receiver` as [tag] for receiver placeholder.

`VICTIM_REQUIREMENT` is an alias for `ARGUEMENT_LIST.VICTIM.REQUIREMENT` ( see arguments ).

### Player

Many commands implement this functionality, so instead of describing it in each one, they will link to that description. This command type is the same as "other" but victim must be a player ( non-player executor must provide `VICTIM` argument ).


### `CHANNEL_SET`

This command allow you to edit your channel's settings. This is a `Player` command.

`CHANNEL` the alias of channel, log if invalid.

`SWITCH` default false, if true `LEAVE`, `JOIN` and `SET` are useless, you'll switch your channel status ( join if not in otherwise leave )

`LEAVE` default false, if true `JOIN` and `SET` are useless, you'll leave the channel.

`JOIN` default false, if true, you'll join the channel.

`SET` default false, if true you'll talk in this channel.

If leave or switch is true will throw cancel if player isn't in the channel or if try to leave and is the main channel of the player. Else, will throw it if nothing happens ( already in / out / main ).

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
  ALIAS_LIST:
   - staffchannel
  SUCCESS_MESSAGE: COMMAND.CHANNELSTAFF.SUCCESS
  SUCCESS_OTHER_MESSAGE: COMMAND.CHANNELSTAFF.SUCCESS_OTHER
  SUCCESS_TO_MESSAGE: COMMAND.CHANNELSTAFF.SUCCESS_TO
  CANCELED_MESSAGE: COMMAND.CHANNELSTAFF.CANCELED
  CANCELED_OTHER_MESSAGE: COMMAND.CHANNELSTAFF.CANCELED_OTHER
  CANCELED_TO_MESSAGE: COMMAND.CHANNELSTAFF.CANCELED_TO
  CHANNEL: STAFF
  SWITCH: false
  LEAVE: false
  JOIN: true
  SET: true
  ARGUMENT_LIST:
   VICTIM:
    REQUIREMENT: ADMIN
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