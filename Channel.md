You create your own channels, I know this isn't the first plugin to allow this but I was asked to add it because the other plugins were not suitable.

This is inside you `Channel.yml` file.

## `SETTINGS`

Here are the settings for the channels. This is under settings section.

```
SETTINGS:
 ...
```

### `BYPASS_MUTE_REQUIREMENT`

Is the requirement to bypass channel mute.

### `DEFAULT`

This is the name of the default channel.

### `CHANNEL_LIST`

This node is optional, it allow you add some requirement to join some channel on server join.

The node is the name of the channel.

Each node have :

`REQUIREMENT` is the requirement used to join this channel.

`TALK` if true will talk in this channel by default, otherwise will just listen in this channel.

<details>
 <summary>Example</summary>

```
...
 CHANNEL_LIST:
  STAFF:
   REQUIREMENT: STAFF
   TALK: true
```

</details>

******

## `CHANNEL_LIST`

Here you can create you channels. This is under channel list section.

```
CHANNEL_LIST:
 ...
```

Each channel have node of `BASE` type. And have node as id.

<details>
<summary>Type list</summary>

### `BASE` ( Free )

This channel will send message only to player who listen it.

`ALLOW_IN` default false, if true player will can talk in channel, else if ALLOW_OUT is true player will talk in broadcast.

`ALLOW_OUT` default false, if true player will can talk in broadcast with `!` or `*`, if ALLOW_OUT and ALLOW_IN are false channel is muted.

`TRY_OUT` default false, if true instead of getting alone message, will first try if can send message in broadcast.

`MIN_CHAR` default 2, the amount of char required to send the message.

`ALONE` message's path, will send to players who talk alone. `sender` as [tag] for sender placeholder.

`JOIN` message's path, will send to channel's players when a player join the channel. `sender` as [tag] for joiner placeholder.

`LEAVE` message's path, will send to channel's players when a player leave the channel. `sender` as [tag] for leaver placeholder.

`P_JOIN` message's, default VOID, will send to player who join the channel.

`P_LEAVE` message's default VOID, will send to player who leave the channel.

`MUTED` message's path, default VOID, will send to players who talk without talk power. `sender` as [tag] for sender placeholder.

`MUTE_IN` message's path, default VOID, will send to channel's players when private become muted.

`MUTE_OUT` message's path, default VOID, will send to channel's players when broadcast become muted.

`TALK_IN` message's path, default VOID, will send to channel's players. `sender` as [tag] for sender placeholder, `%message%` for sender's message.

`TALK_OUT` message's path, will send to all players. `sender` for sender placeholder, `%message%` for sender's message.

`UNMUTE_IN` message's path, will send to channel's players when private is no longer muted.

`UNMUTE_OUT` message's path, will send to channel's players when broadcast is no longer muted.

<details>
<summary>Example</summary>

```
...
 STAFF:
  TYPE: BASE
  ALLOW_OUT: true
  ALLOW_IN: true
  TRY_OUT: false
  MIN_CHAR: 1
  JOIN: "CHANNEL.STAFF.JOIN"
  LEAVE: "CHANNEL.STAFF.LEAVE"
  P_JOIN: "CHANNEL.STAFF.P_JOIN"
  P_LEAVE: "CHANNEL.STAFF.P_LEAVE"
  TALK_IN: "CHANNEL.STAFF.TALK_IN"
  TALK_OUT: "CHANNEL.STAFF.TALK_OUT"
  ALONE: "CHANNEL.STAFF.ALONE"
  MUTED: "CHANNEL.STAFF.MUTED"
  MUTE_IN: "CHANNEL.STAFF.MUTE_IN"
  MUTE_OUT: "CHANNEL.STAFF.MUTE_OUT"
  UNMUTE_IN: "CHANNEL.STAFF.UNMUTE_IN" 
  UNMUTE_OUT: "CHANNEL.STAFF.UNMUTE_OUT" 
```

</details>

### `GLOBAL` ( Powered )

This channel will send message to all player every time.

<details>
<summary>Example</summary>

```
...
 GLOBAL:
  TYPE: GLOBAL
  ALLOW_OUT: true
  ALLOW_IN: true
  TRY_OUT: false
  MIN_CHAR: 1
  JOIN: "CHANNEL.GLOBAL.JOIN"
  LEAVE: "CHANNEL.GLOBAL.LEAVE"
  P_JOIN: "CHANNEL.GLOBAL.P_JOIN"
  P_LEAVE: "CHANNEL.GLOBAL.P_LEAVE"
  TALK_IN: "CHANNEL.GLOBAL.TALK_IN"
  TALK_OUT: "CHANNEL.GLOBAL.TALK_OUT"
  ALONE: "CHANNEL.GLOBAL.ALONE"
  MUTED: "CHANNEL.GLOBAL.MUTED"
  MUTE_IN: "CHANNEL.GLOBAL.MUTE_IN"
  MUTE_OUT: "CHANNEL.GLOBAL.MUTE_OUT"
  UNMUTE_IN: "CHANNEL.GLOBAL.UNMUTE_IN" 
  UNMUTE_OUT: "CHANNEL.GLOBAL.UNMUTE_OUT" 
```

</details>

### `PRIVATE` ( Powered )

This channel will send message only to sender.

<details>
<summary>Example</summary>

```
...
 PRIVATE:
  TYPE: PRIVATE
  ALLOW_OUT: true
  ALLOW_IN: true
  TRY_OUT: false
  MIN_CHAR: 1
  JOIN: "CHANNEL.PRIVATE.JOIN"
  LEAVE: "CHANNEL.PRIVATE.LEAVE"
  P_JOIN: "CHANNEL.PRIVATE.P_JOIN"
  P_LEAVE: "CHANNEL.PRIVATE.P_LEAVE"
  TALK_IN: "CHANNEL.PRIVATE.TALK_IN"
  TALK_OUT: "CHANNEL.PRIVATE.TALK_OUT"
  ALONE: "CHANNEL.PRIVATE.ALONE"
  MUTED: "CHANNEL.PRIVATE.MUTED"
  MUTE_IN: "CHANNEL.PRIVATE.MUTE_IN"
  MUTE_OUT: "CHANNEL.PRIVATE.MUTE_OUT"
  UNMUTE_IN: "CHANNEL.PRIVATE.UNMUTE_IN" 
  UNMUTE_OUT: "CHANNEL.PRIVATE.UNMUTE_OUT" 
```

</details>

### `PROXIMITY` ( Powered )

This channel will send message only to nearby players.

`DISTANCE` default 16, the distance in block to see other message.

`IGNORE_WORLD` default false, if true will be only coordinate relative, otherwise should be in same wold.

<details>
<summary>Example</summary>

```
...
 PROXIMITY:
  TYPE: PROXIMITY
  ALLOW_OUT: true
  ALLOW_IN: true
  TRY_OUT: false
  MIN_CHAR: 1
  DISTANCE: 16
  IGNORE_WORLD: false
  JOIN: "CHANNEL.PROXIMITY.JOIN"
  LEAVE: "CHANNEL.PROXIMITY.LEAVE"
  P_JOIN: "CHANNEL.PROXIMITY.P_JOIN"
  P_LEAVE: "CHANNEL.PROXIMITY.P_LEAVE"
  TALK_IN: "CHANNEL.PROXIMITY.TALK_IN"
  TALK_OUT: "CHANNEL.PROXIMITY.TALK_OUT"
  ALONE: "CHANNEL.PROXIMITY.ALONE"
  MUTED: "CHANNEL.PROXIMITY.MUTED"
  MUTE_IN: "CHANNEL.PROXIMITY.MUTE_IN"
  MUTE_OUT: "CHANNEL.PROXIMITY.MUTE_OUT"
  UNMUTE_IN: "CHANNEL.PROXIMITY.UNMUTE_IN" 
  UNMUTE_OUT: "CHANNEL.PROXIMITY.UNMUTE_OUT" 
```

</details>

### `TEAM` ( Powered )

This channel will send message to player member of same vanilla team.

<details>
<summary>Example</summary>

```
...
 TEAM:
  TYPE: TEAM
  ALLOW_OUT: true
  ALLOW_IN: true
  TRY_OUT: false
  MIN_CHAR: 1
  JOIN: "CHANNEL.TEAM.JOIN"
  LEAVE: "CHANNEL.TEAM.LEAVE"
  P_JOIN: "CHANNEL.TEAM.P_JOIN"
  P_LEAVE: "CHANNEL.TEAM.P_LEAVE"
  TALK_IN: "CHANNEL.TEAM.TALK_IN"
  TALK_OUT: "CHANNEL.TEAM.TALK_OUT"
  ALONE: "CHANNEL.TEAM.ALONE"
  MUTED: "CHANNEL.TEAM.MUTED"
  MUTE_IN: "CHANNEL.TEAM.MUTE_IN"
  MUTE_OUT: "CHANNEL.TEAM.MUTE_OUT"
  UNMUTE_IN: "CHANNEL.TEAM.UNMUTE_IN" 
  UNMUTE_OUT: "CHANNEL.TEAM.UNMUTE_OUT" 
```

</details>

</details>