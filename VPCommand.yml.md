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