Here you can create death message for VanillaPlus, edit Damage amount and re-spawn type.

This is inside Versus.yml

## `SETTINGS`

Here you can configure the settings of versus. This is under settings section.

```
SETTINGS:
 ...
```

`IPVP_DEFAULT` this is the default message for ipvp death.

`PVE_DEFAULT` this is the default message for pve death.

`PVP_DEFAULT` this is the default message for pvp death.

`OFFLINE_DEATH` this is the message for offline death. Note, can die offline without plugin.

`LOG` if true will log if death append without message configured.

`RESPAWN_TYPE` is the respawn type, can be :
* WORLD_SPAWN, will send player to world spawn when die.
* SERVER_SPAWN, will send player to server spawn when die.
* PLAYER_SPAWN, will send player to his bed spawn if set otherwise will send to server spawn when die.
* SPEC, will set player in spectator gamemode when die.

## `DAMAGE_MODIFIER`

Here you can configure damage modifier. This is under damage modifier section.

```
DAMAGE_MODIFIER:
 ...
```

Node is damage type and value is percent of initial value. Note, if you set to 0, you still take damage but without losing life, if you set to -1 will cancel the damage.

<details>
<summary>Example</summary>

```
DAMAGE_MODIFIER:
 FALL: 1000 # Now you can't fall.
 FALLING_BLOCK: -1 # Now you head is stronger than anvil
```

</details>

## `PVP`

Here you can configure message from pvp death. This is under pvp node.

```
PVP:
 ...
```

Each node is damage cause, basically, only `ENTITY_ATTACK`, `THORNS`, `WITHER`, `FIRE_TICK`, `MAGIC` and `PROJECTILE` are used. Value are message path. `sender` as [tag] for killer placeholder and `receiver` as [tag] for killed placeholder.

## `IPVP`

Here you can configure message from ipvp death. This is under ipvp node.

```
IPVP:
 ...
```

Each node is damage cause or entity type since WITHER is damage cause and entity type, we use WITHER_BOSS for wither boss. `sender` as [tag] for killer placeholder and `receiver` as [tag] for killed placeholder.

## `PVE`

Here you can configure message from pve death. This is under pve node.

```
PVE:
 ...
```

Each node is damage cause or entity type since WITHER is damage cause and entity type, we use WITHER_BOSS for wither boss. `receiver` as [tag] for killed placeholder.

## `CUSTOM_PVP`

Here you can configure message from custom pvp death. This is under custom pvp node. Basically this is not used without specific plugin.

```
CUSTOM_PVP:
 ...
```

Each node is custom type with path of message as value. `sender` as [tag] for killer placeholder and `receiver` as [tag] for killed placeholder.

## `CUSTOM_IPVP`

Here you can configure message from custom ipvp death.

```
CUSTOM_IPVP:
 ...
```

Each node is custom type with path of message as value. `sender` as [tag] for killer placeholder and `receiver` as [tag] for killed placeholder.


## `CUSTOM_PVE`

Here you can configure message from custom pve death.

```
CUSTOM_PVE:
 ...
```

Each node is custom type with path of message as value. `receiver` as [tag] for killed placeholder.