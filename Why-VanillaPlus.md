## What new ?

You can create menu with ChestCommand or BossChop, but ChestCommand isn't enought powerfull and BossChop isn't friendly user. And any plugin allow you translate your menu.

You can use PlaceHolderApi for placeholder but will be really less improved since for each message all loaded placeholder are tried.

Since almost nobody use translation api I added death's message manager and achievement even if I know that some good plugin already do it.

Message are created by access path, like this you can use same message lots of time without overload your server.

All message are configurable with MessageComponent which allow you to chose what kind of message it's ( raw message, title, subtitle, header and footer, action bar, ... ).

I use requirement instead of permission, this allow you to configure what is required for each action ( permission, object, currency, ... ).

You can create your own command, instead of create lot of command you could never use you can create your own path, requiement, message and edit them if they do same thing ( ex: "/spawn" and "/warp mining" are just teleport to coordinates ).

### Borred of minecraft "static" ?

Create your own food, with effect, food, saturation and sound.

Edit block value like explosion resistance, if can explode or not and even if can mine it.
Remove item recipe and add new one.
