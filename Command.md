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

Each command have those node :

`DESCRIPTION` is message component's path, used in /help.

`USAGE` is message component's path, used in /help or when fail command.

`REQUIREMENT` is a requirement, needed to execute the command, if not set will not require anything.

`TAKE_REQUIREMENT` is a boolean default true, if true will take requirement after perform the command otherwise will only require the requirement. Note, for server performance set it to false when you don't have requirement who take something.

`NO_REQUIREMENT` this message will be sent if you don't have requirement to perform this command. Note if not set will send `SETTINGS.NO_REQUIREMENT` value.

