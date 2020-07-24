This file is usable by all plugins that use the VanillaPlus api. You'll find everything you need to configure everything related to messages in this file.

Starting with the message components, understanding what this is is essential for the use of the plugin because it is used for everything that supports translation. It should not be confused with the messages that are intended to be sent to the player. 

# Translation system
<details><summary>
Details
</summary>

We'll start with the translation part of the plugin, the initial plugin I created was called Language and simply allowed the translation of the messages I was using as well as a translation support for items for another plugin but we'll come back to that in due time.

So VanillaPlus has a translation system, most of the texts in the plugin are configurable and translatable.
To do this, when there is a text to display you can write it yourself, if you have disabled translation, you can write it directly. Otherwise, you have to write the path to this message in the translation file, or its alias if you have created one in the appropriate file. These are the message components explained below.

Moreover, it is possible to separate the translation files, in this way, it increases the ease of reading and organizing your messages, on the other hand, there will be a negligible drop in performance when loading the plugin.

The translation files are located in the Local folder of your plugin, the file must be named with the code of the desired language and end with `.yml`. You can put a subdirectory in the `Local` folder, the name of this one will be added to the paths present in the files it contains.
If I take this example : 

`Locale/en_GB.yml` :

```
FORMAT:
 ENABLED: "&a✔ Enabled"
```

It's the same as this: 

`Locale/FORMAT/en_GB.yml` :

```
ENABLED: "&a✔ Enabled"
```

It is only a question of organization, it is up to you to separate or not the translation files.

NB: nothing prevents you from using the code of a language you don't use to replace a language I wouldn't have thought to add.

So I see you coming, just to translate you have to use a multitude of files, so I stop you immediately because it's not the case, you can use all these files or just use the translation file. Moreover, there is a majority of text that already have a predefined path so that you can just configure it but remain modifiable if you want to reuse an existing translation.

This system is based on a cache that will load in RAM all messages when the plugin is loaded to limit disk access. In order to limit the amount of RAM used, you can choose to reuse the same message several times, this will create a single copy of this message that will be used in the different places needed.

</details>

# Message Components

As I said, message components are meant to be translatable but also, as their name indicates, to be components of the messages and in general will be used for the majority of the texts used by my plugins.

## COMPONENTS_SETTINGS

Here you will find the parameters related to the message components.

##### `LANG`

This is the code of the main language used by the server, if not set will be `en_GB`.

`
LANG: en_GB
`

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

##### `IS_FLAT`

This option allows you to disable translation files, if this option is enabled, you don't have to configure anything else here.

`
IS_FLAT: false
`

##### `LANG_LIST`

All the additional languages on your server. If you don't want translation you can remove this.

```
LANG_LIST:
 - fr_FR
```

##### `USE_DEFAULT_PATH`

Boolean value, default is true. This option allows the use of default translation paths for certain message components.

`
USE_DEFAULT_PATH: true
`

##### `FALLBACK_PLUGIN`

This option allow you to configure a FALLBACK_PLUGIN, that way if your translation ain't found, the API will search in the fallback plugin's translation, If the fallback plugin doesn't have the translation either, it will look in its fallback plugin if it has one and so on.

`
FALLBACK_PLUGIN: VanillaPlus
`

## COMPONENTS_LIST

Here you can configure message components that can be reused later. These are aliases, so you can use the name of the message component instead of its location. This feature is disabled if the translation is flat. Key can only have latin alphanumeric character, `-`, `.` or `_` up to 128 character and can't start or end with `.`.

```
COMPONENTS_LIST:
 #This way, if we use WELCOME as a value for a message component in another configuration file, it will redirect to `FORMAT.WELCOME`.
 WELCOME: FORMAT.WELCOME
```

<details> 
  <summary>Type list</summary>

### `ACTION` ( Powered )

Will send message in action's bar ( minecraft add api in 1.11 but created it longer ago )

<details> 
  <summary>Example :</summary>

```
 ...
  ACTION: "This will be displayed in action's bar."
```
or : 

```
 ...
  ACTION: "¤¤5¤¤This will be displayed in action's bar."
```

By adding this prefix, the action message will have priority 5 ( can replace 5 by any value ) and will be sent only if the last action message was sent more than 2 second ago or has lower or equal priority.

Nb : if you don't provide the priority it will be 0.
</details>

### `BASE` ( Free )

Will send message in client chat.

<details> 
  <summary>Example :</summary>

```
 ...
  BASE: "A basic message."
```
</details>

### `BB` ( Powered )

Currently work only with spigot api.

Will send message with json features but more friendly user. I know Codecrafter47 has already create something similar but not improved. Since players can edit chat size I not added line size but mine don't send empty part when change, improving message up to 80% less char sent when lot of BB.

<details> 
  <summary>Example :</summary>

<details> 
  <summary>Bold</summary>

```
 ...
  BB: "[b]This is bold[/b]"
```
</details>

<details> 
  <summary>Italic</summary>

```
 ...
  BB: "[i]This is italic[/i]"
```
</details>

<details> 
  <summary>Underlined</summary>

```
 ...
  BB: "[u]This is underlined[/u]"
```
</details>

<details> 
  <summary>Strikeout</summary>

```
 ...
  BB: "[s]This is strikeout[/s]"
```
</details>

<details> 
  <summary>Color</summary>

```
 ...
  BB: "[color=red]This is red[color=blue] this is blue[/color] but this is red[/color]"
```

</details>

<details> 
  <summary>Url</summary>

```
 ...
  BB: "Tips me [url=paypal.me/Soreth]here[/url]"
```

or
```
 ...
  BB: "Tips me [url]paypal.me/Soreth[/url]"
```
</details>

<details> 
  <summary>Command</summary>

```
 ...
  BB: "Click [command=/spawn]here[/command]"
```

or
```
 ...
  BB: "Do [command]/spawn[/command]"
```

</details>

<details> 
  <summary>Suggest</summary>

If you click on suggest tag the suggestion will replace you current message.

```
 ...
  BB: "[suggest=/msg %sender_name%]%sender_name%[/suggest]"
```

or
```
 ...
  BB: "[suggest]/msg %sender_name%[/suggest]"
```
</details>

<details> 
  <summary>Insert</summary>

If you caps + click on insert tag the insertion message will be inserted in your current message.

```
 ...
  BB: "[insert=Why are you doing this ?]Hi %sender_name%[/insert]"
```

or
```
 ...
  BB: "[insert]Hi[/insert]"
```
</details>

<details> 
  <summary>Hover</summary>

If you move your cursor on hover tag the hover message will be displayed.

```
 ...
  BB: "[hover=%sender_title_lore%]%sender_title_form%[/hover]%sender_name%"
```

</details>

</details>

### `COMMAND` ( Powered )

Will execute the command as the client.

<details> 
  <summary>Example :</summary>

```
 ...
  COMMAND: "teleport %sender_name%"
```
</details>

### `EFFECT` ( Powered )

Will apply potion effect to receiver.

Format is : `EFFECT_TYPE:DURATION:LEVEL:AMBIENT:PARTICLES`.

Note that I use level, not amplifier, that mean level 1 is level 1 not as minecraft where amplifier 1 mean level 2. Can use `\n` for multiple effects.

<details> 
  <summary>Example :</summary>

```
 ...
  EFFECT: "SPEED:1000:2:false:true"
```
</details>

### `SOUND` ( Free )

Will send sound to receiver.

Format is : `SOUND:VOLUME:PITCH`.

Sound can be either a minecraft sound path like `entity.enderman.stare`, a custom minecraft sound path like `atryom.die` or a bukkit sound.

Note, if sound is a custom minecraft sound, that'll do something only if client has custom texture-pack. For bukkit sounds, must be only uppercase with underscores, if so, will log if didn't found a sound.

Nb : Be carefull with sound since they changed 3 times since 1.8.

<details> 
  <summary>Example :</summary>

```
 ...
  NOTE: "ARROW_HIT:1:2" #1.8 Sound
```

```
 ...
  NOTE: "random.successful_hit:1:2"
```
</details>

### `SUBTITLE` ( Free )

Will send subtitle to receiver.

Note, if you don't send a title message after, the minecraft's mechanic do that will not display anything. So if you want send only subtitle you must send an empty title after.

<details> 
  <summary>Example :</summary>

```
 ...
  SUBTITLE: "This is a subtitle"
```
</details>

### `TAB` ( Free )

Will send header and footer to receiver.

To split message you must put `\n\n`, text before will be header and after will be footer.

<details> 
  <summary>Example :</summary>

```
 ...
  TAB: "This is a header \n This is new line on header \n\n This is footer\n This new line in footer"
```
</details>

### `TITLE` ( Free )

Will send title to receiver.

Format is : `FADE_IN:STAY:FADE_OUT:TITLE`

Note, if you have send subtitle to receiver, it will be displayed for each next title until you send an empty subtitle. `FADE_IN`, `STAY` and `FADE_OUT` are in second.

<details> 
  <summary>Example :</summary>

```
 ...
  TITLE: "10:5:2:This is a title"
```
</details>

</details>

****

# Messages

Unlike message components, messages are designed to be sent to the player, for this reason they have the ability to choose between the different types of existing message component defined above.

In this way you will be able to fully configure the experience of your players.

## MESSAGE_SETTINGS

Here you will find the parameters related to the messages.

##### `FALLBACK_PLUGIN`

This option allow you to configure a FALLBACK_PLUGIN, that way if your message ain't found, the API will search in the fallback plugin's messages, If the fallback plugin doesn't have the message either, it will look in its fallback plugin if it has one and so on.

`
FALLBACK_PLUGIN: VanillaPlus
`

## MESSAGE_LIST

Here you can configure message that can be reused later. These are aliases, so you can use the name of the message instead of its location. Key can only have latin alphanumeric character, `-` or `_` up to maximum character.

Common format for a message is : 

```
 `alias`:
  `component type`: `component value`
  #Optional, if not set will be `BASE` type.
  TYPE: `message's type`
  #Optional
  `component type`: `component value`
 # for short format with only `BASE` component and `BASE` message type.
 `alias`: `component value`
```
<details><summary>Example</summary>

```
MESSAGE_LIST:
 #This way, if we use PLAYER_LIST as a value for a message in another configuration file, it will redirect to a `TAB` message with `FORMAT.TAB` as content.
 PLAYER_LIST:
  TAB: FORMAT.TAB
```
</details>

<details> 
  <summary>Type list</summary>

### `BASE` ( Free )

Common type, you'll use this one almost every time. Require node `TYPE` with `BASE` as value and list of message component type and with message as value.
<details> 
  <summary>Example</summary>

```
 ...
  TYPE: BASE
  SOUND: "ARROW_HIT:1:2"
  ACTION: "This will be displayed in action's bar."
```
</details>

### `CHANNEL` ( Powered )

This type allow you edit receiver of message, can be useful sometimes. Require node `TYPE` with `CHANNEL` as value, `CHANNEL` with channel name as value, `REMOVE_SENDER` with true ( as default value ) if you want remove sender from receiver list false otherwise and list of message component type.
<details> 
  <summary>Example</summary>

```
 ...
  TYPE: CHANNEL
  CHANNEL: STAFF
  REMOVE_SENDER: true
  NOTE: "ARROW_HIT:1:2"
  ACTION: "This will be displayed in staff's action's bar."
```
</details>

### `DELAYED` ( Powered )

This type allow you send delayed message, require `TYPE` with `DELAYED` as value, tick delay as node for other message.

<details> 
  <summary>Example</summary>

```
 ...
  TYPE: DELAYED
  0:
   TYPE: BASE
   NOTE: "ARROW_HIT:1:2"
   ACTION: "First message displayed in action's bar."
  20: "Second message displayed in chat"
  50:
   #You can combine message type.
   TYPE: CHANNEL
   CHANNEL: STAFF
   REMOVE_SENDER: false
   SUBTITLE: "This is third message subtitle."
   TITLE: "10:20:10:&cHi staff, you can see this."
```
</details>

### `MULTI` ( Powered )

This type allow you send multiple message at same time, require `TYPE` with `MULTI` as value and node for other message.

<details> 
  <summary>Example</summary>

```
 ...
  TYPE: MULTI
  #Key is only to allow bukkit fully handle it.
  1:
   TYPE: BASE
   NOTE: "ARROW_HIT:1:2"
   ACTION: "First message displayed in action's bar."
  2: 
   TYPE: BASE
   NOTE: "ARROW_HIT:1:0.5"
```
</details>

### `REPEAT` ( Powered )

This type allow you send same message lots of time, require `TYPE` with `REPEAT` as value, `REPEAT_AMOUNT` with amount of repeat as value, `REPEAT_TIME` with amount of tick between two message and list of message component type and with message as value.

<details> 
  <summary>Example</summary>

```
 ...
  TYPE: REPEAT
  REPEAT_AMOUNT: 10
  REPEAT_TIME: 30
  ACTION: "This message will be displayed in action bar for 30 second"
```
</details>

### `REQUIREMENT` ( Powered )

This type allow you send two messages, one for the players who validate the requirement and one for the others players, require `TYPE` with `REQUIREMENT` as value, `REQUIREMENT` with the required requirement as value, `REQUIREMENT_MESSAGE` with the message for player with the requirement as value and list of message component type and with message as value.

<details> 
  <summary>Example</summary>

```
 ...
  TYPE: REPEAT
  REQUIREMENT: ADMIN
  REQUIREMENT_MESSAGE: 
   ACTION: "This message will be displayed in action bar for admin."
  TITLE: "10:5:2:This message will be displayed as title for other player."
```
</details>

</details>

Nb : In the example above, I used direct translation to prevent you from seeing only path, but if you want translate your message you still need to provide message component with translation path.

*************

# Placeholder

Now that we've seen all this, let's move on to the placeholders. The principle of placeholders is, as their name implies, to hold the place. In concrete terms, they are there to be replaced afterwards by something else.

There are three types of placeholders.

#### Static placeholders

There are the static placeholders which will be replaced directly at the plugin startup because they will always return the same thing.

#### General placeholders

The general placeholders, which will display the same thing regardless of the player, depending or independently of the language.

#### User placeholders

And finally the user placeholders, which will display information about the user who is designated by a ``[tag]`` which can take several values depending on the messages to define different people related to it. In each of them, it is possible to replace ``[tag]`` by ``player`` to display the information of the person who receives the message.

Finally, there are placeholders that are already created and usable and others that can be created in the configuration file.

## PLACEHOLDER_LIST

Here you can configure placeholder that can be reused later. 
These are aliases, so you can use the name of the message instead of its location. Key can only have latin alphanumeric character, `-` or `_` up to maximum character.
