Take a minute to read this, as I already said before, this plugin use access path for message.

The more difficult part is this one :

 You have Message and Message component, if you load Message component it will be raw text, useful for menu translation but how for send chat text ?

In the explanation I'll use ``message's path`` for Message and ``component's path`` for Message component.

## Message component

``component's path`` should return a string 
Example :

```
 ENABLED: FORMAT.ENABLE
```
Will search translation on each language files like this :
```
FORMAT:
 ENABLE: "&a✔ Enabled"
```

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

In addition of this, some message/message component have other, I'll specify which one in comment.

*************

## ``Sender PlaceHolder``

Here are Sender PlaceHolder, they're more powerful than static placeholder, that mean harder to explain. All have a variable tag, I gonna use ``[tag]`` in the example. In every message you can use ``player`` to replace ``[tag]`` and it will display your own information.

In addition of this, some message can use other replacement for [tag] I'll specify which one in comment.

<details> 
  <summary>Type list</summary>

### `ABSO` ( Powered )

Will replace `%[tag]_abso%` or `%[tag]_abso_[rate]%` by the [tag]'s absorption's amount multiplied by `[rate]`.

`[rate]` is a double value like `1`, `0.5`, `14.375`, ...

The final amount is rounded with one value after dot, like `4.6`.

Example :
```
You have %player_abso_0.5% absorption's heart.
```

### `CURRENCY` ( Free )

Will replace `%[tag]_currency_[id]%` by [tag]'s currency's amount formatted.

`[id]` is the id of currency.

Example :
```
You have %player_currency_1%.
```

### `ID` ( Free )

Will replace `%[tag]_id%` by [tag]'s id. Id is also your position on server join.

Example :
```
Your the %player_id%° player on this server.
```

### `LIFE` ( Powered )

Will replace `%[tag]_life%` or `%[tag]_life_[rate]%` by the [tag]'s health's amount multiplied by `[rate]`.

`[rate]` is a double value like `1`, `0.5`, `14.375`, ...

The final amount is rounded with one value after dot, like `4.6`.

Example :
```
You have %player_life_0.5% heart.
```

### `NAME` ( Free )

Will replace `%[tag]_name%` by the [tag]'s name or nickname if is nicknamed.

Example :
```
Hi %player_name% and welcome on my server.
```

### `PING` ( Powered )

Will replace `%[tag]_ping%` by the [tag]'s ping in millisecond.

Example :
```
Your ping is %player_ping% ms.
```

### `POS_X`, `POS_Y`, `POS_Z` ( Powered )

Will replace `%[tag]_pos_x%` by the [tag]'s x coordinate.

Will replace `%[tag]_pos_y%` by the [tag]'s y coordinate.

Will replace `%[tag]_pos_z%` by the [tag]'s z coordinate.

Example :
```
I know your location is x : %player_pos_x%, y : %player_pos_y% and z : %player_pos_z%.
```

### `PREFIX` ( Free )

Will replace `%[tag]_prefix%` by the [tag]'s prefix if not nicknamed.

Will replace `%[tag]_prefix_"[replacement]"%` by the [tag]'s prefix if not nicknamed or [replacement].

Example :
```
Hi %player_prefix_"you're nicknamed and you're nickname is : "%%player_name%.
```

### `PREFIX_COLOR` ( Free )

Will replace `%[tag]_prefix_color%` by the [tag]'s prefix color if not nicknamed.

Will replace `%[tag]_prefix_color_"[replacement]"%` by the [tag]'s prefix color if not nicknamed or [replacement].

Prefix color is the two last char of prefix.

Example :
```
Hi %player_prefix_color_"&8[&c-&8]&c"%%player_name%.
```

### `REAL_NAME` ( Free )

Will replace `%[tag]_real_name%` by the [tag]'s name even if nicknamed.

Example :
```
Hi %player_real_name%.
```

### `REAL_PREFIX` ( Free )

Will replace `%[tag]_real_prefix%` by the [tag]'s prefix even if nicknamed.

Example :
```
Hi %player_real_prefix%%player_real_name%.
```

### `REAL_PREFIX_COLOR` ( Free )

Will replace `%[tag]_real_prefix_color%` by the [tag]'s prefix's color even if nicknamed.

Prefix color is the two last char of prefix.

Example :
```
Hi %player_real_prefix_color%%player_real_name%.
```

### `REAL_SUFFIX` ( Free )

Will replace `%[tag]_real_suffix%` by the [tag]'s suffix even if nicknamed.

Example :
```
Hi %player_real_suffix%%player_real_name%.
```

### `REAL_SUFFIX_COLOR` ( Free )

Will replace `%[tag]_real_suffix_color%` by the [tag]'s suffix's color even if nicknamed.

Example :
```
Hi %player_real_suffix_color%%player_real_name%.
```

### `STAT` ( Free )

Will replace `%[tag]_stat_[id]%` by [tag]'s stat's amount.

`[id]` is the id of stat.

Example :
```
You have %player_stat_1% kill, assuming stat '1' refer to player kill.
```
### `STAT_SESSION` ( Free )

Will replace `%[tag]_stat_session_[id]%` by [tag]'s stat session's amount.

Session is determined by `KEEP_IN_MEMORY` time.

Example :
```
You have %player_stat_session_1% kill this session, assuming stat '1' refer to player kill.
```

### `SETTING` ( Free )

Will replace `%[tag]_setting_[name]%` by [tag]'s setting's state.

Example :
```
Your mp are %player_setting_MP%.
```

### `SUFFIX` ( Free )

Will replace `%[tag]_suffix%` by the [tag]'s suffix if not nicknamed.

Will replace `%[tag]_suffix_"[replacement]"%` by the [tag]'s suffix if not nicknamed or [replacement].

Example :
```
Hi %player_name%%player_suffix_"&7 <== this guy is nicknamed"%.
```

### `SUFFIX_COLOR` ( Free )

Will replace `%[tag]_suffix_color%` by the [tag]'s suffix color if not nicknamed.

Will replace `%[tag]_suffix_color_"[replacement]"%` by the [tag]'s suffix color if not nicknamed or [replacement].

Suffix color is the two last char of prefix.

Example :
```
Hi %player_name%%player_suffix_color_"&8[&c<&7-&8]&c"%.
```
</details>

*************

## Message

``message's path`` should return a string or a configuration section.
Example :

```
 JOIN: PLAYER.JOIN
```
Will search translation on each language files like this :
```
PLAYER:
 JOIN: "%VPP%&7%sender_prefix%%sender_name% &6 has joined !"
```
