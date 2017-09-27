Take a minute to read this, as I already said before, this plugin use access path for message.

The more difficult part is this one :

 You have Message and Message component, if you load Message component it will be raw text, useful for menu translation but how for send chat text ?

In the explanation I'll use ``message's path`` for Message and ``component's path`` for Message component.

## Message component

``component's path`` should return a string 
<details> 
  <summary>Example :</summary>

```
 ENABLED: FORMAT.ENABLE
```
Will search translation on each language files like this :
```
FORMAT:
 ENABLE: "&a✔ Enabled"
```
</details>

<details> 
  <summary>Type list</summary>

### `ACTION` ( Powered )

Will send message in action's bar ( minecraft add api in 1.11 but create it longer ago )

<details> 
  <summary>Example :</summary>

```
 ...
  ACTION: "This will be displayed in action's bar."
```
</details>

### `BB` ( Powered )

Currently work only with spigot api.

Will send message with json features but more friendly user. I know Codecrafter47 has already create something similar but not improved. Since players can edit chat size I not added line size but mine don't send empty part when change.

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

### `CONSOLE` ( Free )

Will send message in console.

<details> 
  <summary>Example :</summary>

```
 ...
  CONSOLE: "This will be displayed in console."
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

### `NOTE` ( Powered )

Will send sound to receiver.

Format is : `SOUND:VOLUME:PITCH`.

Note, is sound not a vanilla sound will send as access path sound, that'll do something only if client has custom texture-pack.

<details> 
  <summary>Example :</summary>

```
 ...
  NOTE: "ARROW_HIT:1:2"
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

## `PlaceHolder`

This is in PlaceHolder folder, it can be found at /plugins/VanillaPlus/PlaceHolder.yml
To create static PlaceHolder ( will overwrite MessageComponent on load, useful when message have variables or prefix ) you need key ( only rule, each key is unique but never mind what it's ) and section.
```
1:
 ...
```
Here the key is '1' now how we configure a placeholder ?

You need specify which `TYPE` you want to use.
```
1:
 TYPE: BASE
 ...
```
If type is `BASE` you can remove it because it's default type, but since it don't change anything I suggest you to keep it ( I know in default file I don't keep it :P ).

In addition of this, some message/message component have other, I'll specify which one in comment.

<details> 
  <summary>Type list</summary>

### `BASE` ( Free )

This type need `PLACEHOLDER` and `REPLACEMENT`.
<details> 
  <summary>Example</summary>

This example will replace all `%VPP%` with `&8[&cVanillaPlus&8]&7 ` useful for message's prefix.
```
1:
 TYPE: BASE
 PLACEHOLDER: "VPP"
 REPLACEMENT: "&8[&cVanillaPlus&8]&7 "
```
This example will replace all `%tipsurl%` with `http://www.paypal.me/Soreth` useful for message's variable.
```
1:
 TYPE: BASE
 PLACEHOLDER: "tipsurl"
 REPLACEMENT: "http://www.paypal.me/Soreth"
```
</details>

### `COMPONENT` ( Powered )

This type need `PLACEHOLDER` and `REPLACEMENT`.
<details> 
  <summary>Example</summary>

This example will replace all `%currencytag%` with component at `FORMAT.CURRENCY` useful for message's translatable prefix.
```
1:
 TYPE: COMPONENT
 PLACEHOLDER: "currencytag"
 REPLACEMENT: "FORMAT.CURRENCY"
```
</details>

</details>

*************

## ``Sender PlaceHolder``

Here are Sender PlaceHolder, they're more powerful than static placeholder, that mean harder to explain. All have a variable tag, I gonna use ``[tag]`` in the example. In every message you can use ``player`` to replace ``[tag]`` and it will display your own information.

In addition of this, some message can use other replacement for [tag] I'll specify which one in comment.

<details> 
  <summary>Type list</summary>

**********
* [Absorption](https://github.com/dracnis/VanillaPlus/wiki/Messages#abso--powered-)
* [Currency](https://github.com/dracnis/VanillaPlus/wiki/Messages#currency--free-)
* [Currency](https://github.com/dracnis/VanillaPlus/wiki/Messages#currency_amount--free-)
* [Id](https://github.com/dracnis/VanillaPlus/wiki/Messages#id--free-)
* [Life](https://github.com/dracnis/VanillaPlus/wiki/Messages#life--powered-)
* [Name](https://github.com/dracnis/VanillaPlus/wiki/Messages#name--free-)
* [Ping](https://github.com/dracnis/VanillaPlus/wiki/Messages#ping--powered-)
* [Position](https://github.com/dracnis/VanillaPlus/wiki/Messages#pos_x-pos_y-pos_z--powered-)
* [Prefix](https://github.com/dracnis/VanillaPlus/wiki/Messages#prefix--free-)
* [Prefix color](https://github.com/dracnis/VanillaPlus/wiki/Messages#prefix_color--free-)
* [Real name](https://github.com/dracnis/VanillaPlus/wiki/Messages#real_name--free-)
* [Real prefix](https://github.com/dracnis/VanillaPlus/wiki/Messages#real_prefix--free-)
* [Real prefix color](https://github.com/dracnis/VanillaPlus/wiki/Messages#real_prefix_color--free-)
* [Real suffix](https://github.com/dracnis/VanillaPlus/wiki/Messages#real_suffix--free-)
* [Real suffix color](https://github.com/dracnis/VanillaPlus/wiki/Messages#real_suffix_color--free-)
* [Stat](https://github.com/dracnis/VanillaPlus/wiki/Messages#stat--free-)
* [Stat session](https://github.com/dracnis/VanillaPlus/wiki/Messages#stat_session--free-)
* [Settings](https://github.com/dracnis/VanillaPlus/wiki/Messages#settings--free-)
* [Suffix](https://github.com/dracnis/VanillaPlus/wiki/Messages#suffix--free-)
* [Suffix color](https://github.com/dracnis/VanillaPlus/wiki/Messages#suffix_color--free-)
* [Title name](https://github.com/dracnis/VanillaPlus/wiki/Messages#title_name--free-)
* [Title amount](https://github.com/dracnis/VanillaPlus/wiki/Messages#title_amount--powered-)
* [Title name form](https://github.com/dracnis/VanillaPlus/wiki/Messages#title_name_form--free-)
* [Title description](https://github.com/dracnis/VanillaPlus/wiki/Messages#title_description--free-)
********

### `ABSO` ( Powered )

Will replace `%[tag]_abso%` or `%[tag]_abso_[rate]%` by the [tag]'s absorption's amount multiplied by `[rate]`.

`[rate]` is a double value like `1`, `0.5`, `14.375`, ...

The final amount is rounded with one value after dot, like `4.6`.

<details> 
  <summary>Example :</summary>

```
You have %player_abso_0.5% absorption's heart.
```
</details>

### `CURRENCY` ( Free )

Will replace `%[tag]_currency_[id]%` by [tag]'s currency's amount formatted and name.

`[id]` is the id of currency.

<details> 
  <summary>Example :</summary>

```
You have %player_currency_1%.
```
</details>

### `CURRENCY_AMOUNT` ( Free )

Will replace `%[tag]_currency_amount_[id]%` by [tag]'s currency's amount formatted without name.

`[id]` is the id of currency.

<details> 
  <summary>Example :</summary>

```
You have %player_currency_1% Coin.
```
</details>

### `ID` ( Free )

Will replace `%[tag]_id%` by [tag]'s id. Id is also your position on server join.

<details> 
  <summary>Example :</summary>

```
Your the %player_id%° player on this server.
```
</details>

### `LIFE` ( Powered )

Will replace `%[tag]_life%` or `%[tag]_life_[rate]%` by the [tag]'s health's amount multiplied by `[rate]`.

`[rate]` is a double value like `1`, `0.5`, `14.375`, ...

The final amount is rounded with one value after dot, like `4.6`.

<details> 
  <summary>Example :</summary>

```
You have %player_life_0.5% heart.
```
</details>

### `NAME` ( Free )

Will replace `%[tag]_name%` by the [tag]'s name or nickname if is nicknamed.

<details> 
  <summary>Example :</summary>

```
Hi %player_name% and welcome on my server.
```
</details>

### `PING` ( Powered )

Will replace `%[tag]_ping%` by the [tag]'s ping in millisecond.

<details> 
  <summary>Example :</summary>

```
Your ping is %player_ping% ms.
```
</details>

### `POS_X`, `POS_Y`, `POS_Z` ( Powered )

Will replace `%[tag]_pos_x%` by the [tag]'s x coordinate.

Will replace `%[tag]_pos_y%` by the [tag]'s y coordinate.

Will replace `%[tag]_pos_z%` by the [tag]'s z coordinate.

<details> 
  <summary>Example :</summary>

```
I know your location is x : %player_pos_x%, y : %player_pos_y% and z : %player_pos_z%.
```
</details>

### `PREFIX` ( Free )

Will replace `%[tag]_prefix%` by the [tag]'s prefix if not nicknamed.

Will replace `%[tag]_prefix_"[replacement]"%` by the [tag]'s prefix if not nicknamed or [replacement].

Note, replacement can't have `"%` inside you still can do something like this if you need it `&7"&7%` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.

<details> 
  <summary>Example :</summary>

```
Hi %player_prefix_"you're nicknamed and you're nickname is : "%%player_name%.
```
</details>

### `PREFIX_COLOR` ( Free )

Will replace `%[tag]_prefix_color%` by the [tag]'s prefix color if not nicknamed.

Will replace `%[tag]_prefix_color_"[replacement]"%` by the [tag]'s prefix color if not nicknamed or [replacement].

Note, replacement can't have `"%` inside you still can do something like this if you need it `&7"&7%` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.

Prefix color is the two last char of prefix.

<details> 
  <summary>Example :</summary>

```
Hi %player_prefix_color_"&8[&c-&8]&c"%%player_name%.
```
</details>

### `REAL_NAME` ( Free )

Will replace `%[tag]_real_name%` by the [tag]'s name even if nicknamed.

<details> 
  <summary>Example :</summary>

```
Hi %player_real_name%.
```
</details>

### `REAL_PREFIX` ( Free )

Will replace `%[tag]_real_prefix%` by the [tag]'s prefix even if nicknamed.

<details> 
  <summary>Example :</summary>

```
Hi %player_real_prefix%%player_real_name%.
```
</details>

### `REAL_PREFIX_COLOR` ( Free )

Will replace `%[tag]_real_prefix_color%` by the [tag]'s prefix's color even if nicknamed.

Prefix color is the two last char of prefix.

<details> 
  <summary>Example :</summary>

```
Hi %player_real_prefix_color%%player_real_name%.
```
</details>

### `REAL_SUFFIX` ( Free )

Will replace `%[tag]_real_suffix%` by the [tag]'s suffix even if nicknamed.

<details> 
  <summary>Example :</summary>

```
Hi %player_real_suffix%%player_real_name%.
```
</details>

### `REAL_SUFFIX_COLOR` ( Free )

Will replace `%[tag]_real_suffix_color%` by the [tag]'s suffix's color even if nicknamed.

<details> 
  <summary>Example :</summary>

```
Hi %player_real_suffix_color%%player_real_name%.
```
</details>

### `STAT` ( Free )

Will replace `%[tag]_stat_[id]%` by [tag]'s stat's amount.

`[id]` is the id of stat.

<details> 
  <summary>Example :</summary>

```
You have %player_stat_1% kill, assuming stat '1' refer to player kill.
```
</details>

### `STAT_SESSION` ( Free )

Will replace `%[tag]_stat_session_[id]%` by [tag]'s stat session's amount.

Session is determined by `KEEP_IN_MEMORY` time.

<details> 
  <summary>Example :</summary>

```
You have %player_stat_session_1% kill this session, assuming stat '1' refer to player kill.
```
</details>

### `SETTING` ( Free )

Will replace `%[tag]_setting_[name]%` by [tag]'s setting's state.

<details> 
  <summary>Example :</summary>

```
Your mp are %player_setting_MP%.
```
</details>

### `SUFFIX` ( Free )

Will replace `%[tag]_suffix%` by the [tag]'s suffix if not nicknamed.

Will replace `%[tag]_suffix_"[replacement]"%` by the [tag]'s suffix if not nicknamed or [replacement].

Note, replacement can't have `"%` inside you still can do something like this if you need it `&7"&7%` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.

<details> 
  <summary>Example :</summary>

```
Hi %player_name%%player_suffix_"&7 <== this guy is nicknamed"%.
```
</details>

### `SUFFIX_COLOR` ( Free )

Will replace `%[tag]_suffix_color%` by the [tag]'s suffix color if not nicknamed.

Will replace `%[tag]_suffix_color_"[replacement]"%` by the [tag]'s suffix color if not nicknamed or [replacement].

Note, replacement can't have `"%` inside you still can do something like this if you need it `&7"&7%` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.
Suffix color is the two last char of prefix.

<details> 
  <summary>Example :</summary>

```
Hi %player_name%%player_suffix_color_"&8[&c<&7-&8]&c"%.
```
</details>

### `TITLE_NAME` ( Free )

Will replace `%[tag]_title_name%` by the [tag]'s title's name.

<details> 
  <summary>Example :</summary>

```
Hi %player_title_name%%player_name%.
```
</details>

### `TITLE_AMOUNT` ( Powered )

Will replace `%[tag]_title_amount_[value]%` by the [tag]'s title's amount.

`[value]` is title's rank, if 0 count all owned title.

<details> 
  <summary>Example :</summary>

```
You have %player_title_amount_0% title including %player_title_amount_1% in rank 1.
```
</details>

### `TITLE_NAME_FORM` ( Free )

Will replace `%"[prefix]"_[tag]_title_name_form_"[suffix]"%` by the [tag]'s title's name with prefixed by [prefix] and suffixed by [suffix].

Note, prefix can't have `"_` inside you still can do something like this if you need it `&7"&7_` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.

Note, suffix can't have `"%` inside you still can do something like this if you need it `&7"&7%` ( add the same color between them ). Since I added this fix, long replacement can overload your server, by long I mean thousands of char but be careful.

<details> 
  <summary>Example :</summary>

```
Hi %"&8["_player_title_name_form_"&8]"%%player_name%.
```
</details>

### `TITLE_DESCRIPTION` ( Free )

Will replace `%[tag]_title_lore%` by the [tag]'s title's description.

<details> 
  <summary>Example :</summary>

```
%player_title_name_form% -> %player_title_lore%.
```
</details>

</details>

*************

## Message

``message's path`` can return a string for basic message ( message component `BASE` ).
Example :

```
 JOIN: PLAYER.JOIN
```
Will search translation on each language files like this :
```
PLAYER:
 JOIN: "%VPP%&7%sender_prefix%%sender_name% &6 has joined !"
```

``message's path`` can also return a section.

<details> 
  <summary>Type list</summary>

### `BASE` ( Free )

Common type, you'll use this one almost every time. Require node `TYPE` with `BASE` as value and list of message component type and with message as value.
<details> 
  <summary>Example</summary>

```
 ...
  TYPE: BASE
  NOTE: "ARROW_HIT:1:2"
  ACTION: "This will be displayed in action's bar."
```
</details>

### `CHANNEL` ( Powered )

This type allow you edit receiver of message, can be useful sometimes. Require node `TYPE` with `CHANNEL` as value, `CHANNEL` with channel name as value, `REMOVE_SENDER` with true if you want remove sender from receiver list false otherwise and list of message component type and with message as value under `SUB` node.
<details> 
  <summary>Example</summary>

```
 ...
  TYPE: CHANNEL
  CHANNEL: STAFF
  REMOVE_SENDER: true
  SUB:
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
   TYPE: CHANNEL
   CHANNEL: STAFF
   REMOVE_SENDER: false
   SUB:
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

This type allow you send same message lots of time, require `TYPE` with `REPEAT` as value, `REPEAT_AMOUNT` with amount of repeat as value, `REPEAT_TIME` with amount of tick between two message and list of message component type and with message as value under `SUB` node.

<details> 
  <summary>Example</summary>

```
 ...
  TYPE: REPEAT
  REPEAT_AMOUNT: 10
  REPEAT_TIME: 30
  SUB:
   ACTION: "This message will be displayed in action bar for 30 second"
```
</details>

</details>

*************