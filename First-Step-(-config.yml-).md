Start with the easiest, config.yml is very lite and simple.

The main configuration folder for VanillaPlus can be found at /plugins/VanillaPlus/config.yml

Please note that the configuration does not automatically update when new options are added. The default options are used if nothing is found in the file.

`CONSOLE_NAME` is the name of the console, displayed when console execute command to player. Bukkit default is `CONSOLE`, VanillaPlus default is `@Console`.

## Index

* [Language](https://github.com/dracnis/VanillaPlus/wiki/First-Step-(-config.yml-)#language-configuration)
* [Menu](https://github.com/dracnis/VanillaPlus/wiki/First-Step-(-config.yml-)#menu-configuration)
* [Message component](https://github.com/dracnis/VanillaPlus/wiki/First-Step-(-config.yml-)#message-component-configuration)
* [Player](https://github.com/dracnis/VanillaPlus/wiki/First-Step-(-config.yml-)#player-configuration)

*************
## Language configuration
### `LANG`

The default server language, if not set English will be used.
You can find language file at /plugins/VanillaPlus/Locale/{Code}.yml

`
LANG: en_GB
`

### `LANG_LIST`

All the additional languages on your server. If you don't want translation you can remove this.


```
LANG_LIST:
 - fr_FR 
 - es_ES
```

<details> 
  <summary>Supported language</summary>

| Language name | Language code |
|---------------|---------------|
|AFRIKAANS|af_ZA|
|ARABIC|ar_SA|
|ARMENIAN|hy_AM|
|BAHASA_INDONESIA|id_ID|
|BULGARIAN|bg_BG|
|CATALAN|ca_ES|
|CHINESE_SIMPLIFIED|zh_CN|
|CHINESE_TRADITIONAL|zh_TW|
|CROATIAN|hr_HR|
|CZECH|cs_CZ|
|DANISH|da_DK|
|DUTCH|nl_NL|
|ENGLISH|en_GB|
|ENGLISH_AUSTRALIAN|en_AU|
|ENGLISH_CANADIAN|en_CA|
|ESPERANTO|eo_EO|
|ESTONIAN|et_EE|
|FINNISH|fi_FI|
|FRENCH|fr_FR|
|FRENCH_CANADIAN|fr_CA|
|GALICIAN|gl_ES|
|GEORGIAN|ka_GE|
|GERMAN|de_DE|
|GREEK|el_GR|
|HEBREW|he_IL|
|HUNGARIAN|hu_HU|
|ICELANDIC|is_IS|
|ITALIAN|it_IT|
|JAPANESE|ja_JP|
|KOREAN|ko_KR|
|LITHUANIAN|lt_LT|
|LATVIAN|lv_LV|
|MALTI|mt_MT|
|NORWEGIAN|nb_NO|
|PIRATE_SPEAK|en_PT|
|POLISH|pl_PL|
|PORTUGUESE|pt_PT|
|ROMANIAN|ro_RO|
|RUSSIAN|ru_RU|
|SERBIAN|sr_SP|
|SLOVENIAN|sl_SI|
|SPANISH|es_ES|
|SPANISH_ARGENTINEAN|es_AR|
|SPANISH_MEXICO|es_MX|
|SPANISH_URUGUAY|es_UY|
|SPANISH_VENEZUELA|es_VE|
|SWEDISH|sv_SE|
|THAI|th_TH|
|TURKISH|tr_TR|
|UKRAINIAN|uk_UA|
|VIETNAMESE|vi_VI|
*************
</details>

*************
## Menu configuration

This is under menu section.


```
MENU:
 ...
```
### `DELAY`

Anti spam click delay in millisecond. Default is 1000. Prevent overloading server on complex menu.

`
 DELAY: 500
`

### `PLAYER_MENU`

If you want use menu in a player inventory, useful on lobby server, rp server or if you want non-premium inventory's size.
You can try lobby, rp and restriction.

`
 PLAYER_MENU: lobby
`
*************
## Message component configuration

This is under message component section.

```
MESSAGE_COMPONENT:
 ...
``` 
All message component are access path.

Example :

```
 ENABLED: FORMAT.ENABLE
```
Will search translation on each language files like this :
```
FORMAT:
 ENABLE: "&a✔ Enabled"
```

### `ENABLED/DISABLED`

Will be used when need display state.

```
 ENABLED: FORMAT.ENABLED
 DISABLED: FORMAT.DISABLED
```

### Time

```
 SECOND_NULL: FORMAT.SECOND_NULL
```
Will be used when no second.

```
 SECOND_ONE: FORMAT.SECOND_ONE
```
Will be used when one second.

```
 SECOND: FORMAT.SECOND
```
Will be used when some second, you can use `value` placeholder for specified value.

```
 MINUTE_NULL: FORMAT.MINUTE_NULL
 MINUTE_ONE: FORMAT.MINUTE_ONE
 MINUTE: FORMAT.MINUTE
```
Same but for minute.

```
 HOUR_NULL: FORMAT.HOUR_NULL
 HOUR_ONE: FORMAT.HOUR_ONE
 HOUR: FORMAT.HOUR
```
Same but for hour.

*************
## Player configuration

This is under player section.

```
PLAYER:
 ...
``` 
### `JOIN`

Message path, sent when a player join. `sender` `[tag]` added for sender placeholder, `sender` is the player who join.

```
 JOIN: PLAYER.JOIN
```

### `PJOIN`

Message path, sent when a player join and only to this one.

```
 PJOIN: PLAYER.PJOIN
```

### `LEAVE`

Message path, sent when a player leave. `sender` `[tag]` added for sender placeholder, `sender` is the player who leave.

```
 LEAVE: PLAYER.LEAVE
```
### `TAB_DISPLAY`

This is display type, hard config start here, by default you only have `BASE` type.
You can add other plugin that add other type.
```
 TAB_DISPLAY: BASE
```
<details> 
  <summary>Usage</summary>

### `BASE`

This type will sort tab list by group priority, each priority can have only one prefix and one suffix, that mean if you have player with different suffix all other player will be updated.

It work with player permission, format look like this :

Prefix : `prefix.10.&cadmin` That mean prefix for admin will be a red admin and will have priority of 10.

Suffix : `suffix.10.&7`

Since it work with permission, uppercase don't work, that's why I cast result with the first char as uppercase.

*************
</details>

### `NICK_PRIORITY`

This is integer, the higher it is the last it will be displayed on tab, if you use higher than default group priority nicknamed will be displayed after other player on tab so I command use same as default group level on your server
```
 NICK_PRIORITY: 1000
```
### `NICK_PREFIX`

If you don't use default group priority for nicknamed player use this to edit prefix. If size longer than 16 char keep only 16 first char.
```
 NICK_PREFIX: "&7"
```
### `NICK_SUFFIX`

If you don't use default group priority for nicknamed player use this to edit suffix. If size longer than 16 char keep only 16 first char.
```
 NICK_SUFFIX: "&f"
```
### `SERVER_SPAWN`

Allow you edit server spawn-point, if player is teleport same tick as first connection he become invisible, that's why you have short amount of time before teleport.
```
 SERVER_SPAWN:
  WORLD: world
  X: 0.5
  Y: 61
  Z: 0.5
  YAW: 0.0
  PITCH: 0.0
```

### `KEEP_IN_MEMORY`

How many time we need to keep player in memory if offline, in minute.
```
 KEEP_IN_MEMORY: 5
```
## Player Requirement

Hard to understand since this plugin is the first to use this, I only explain what they do here, go to requirement page for more information.

### `MESSAGE_REQUIREMENT`

This is the requirement to send JOIN and LEFT message.
```
 MESSAGE_REQUIREMENT: PREMIUM && !NICK
```
### `ERROR_REQUIREMENT`

This is the requirement to see errors on join.
```
 ERROR_REQUIREMENT: ADMIN
```
### `BYPASS_PM_REQUIREMENT`

This is the requirement to bypass private message restriction.
```
 BYPASS_PM_REQUIREMENT: ADMIN
```
### `BYPASS_SPAWN_TP`

This is the requirement to bypass teleport on join.
```
 BYPASS_SPAWN_TP: ADMIN
```
### `GM_TELEPORT`

This is the requirement to use game-mode 3 teleport.
```
 GM_TELEPORT: ADMIN
```
## Player storage

### `STORAGE`

This is the name of storage used for store main information on player. If not found will try to use first created storage.
```
 STORAGE: main
```