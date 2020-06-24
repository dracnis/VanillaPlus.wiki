Before we start talking about the plugin in more detail, we need to see some basics that will be omnipresent in it and that we must therefore master.

# Manager

The principle of a manager is, as its name suggests, to manage. On this plugin, most of the content goes through a manager. There are different types of managers that we will see later, for now, it should be known that each of them has certainly common properties.

A handler is used to automatically create an object from your configuration file, they have the ability to create different types of objects, some present in VanillaPlus, others in VanillaPlusPowered and others that could be added by other plugins, either mine or those of other developers.

These different types of objects often configure themselves and each other in different ways, so it is important to look at the documentation.

The managers index some of the objects created so that they can be reused in other places without the need to reconfigure the exact same object. The index of these objects is an alias, this alias can be used wherever an object of the same type is requested. To illustrate a minimum, if you have a predefined message that says the same thing all the time, instead of writing it every time, it will be written only once with an alias that will be used instead, so if you change the object, here a message, you only need to do it once.

There are three groups of handlers in my plugin :

## General manager

They have their indexes shared with all plugins, which means that the alias can be created only once for this object regardless of the plugin, and it can be used in all plugins.

This is notably the case for what is collectable such as statistics, money, titles, ...

## Global manager

Unlike generals, global managers create aliases that can be accessed globally. The difference here is that this is no longer a requirement, so you can have your WELCOME message twice, once in vanillaplus and once in another plugin, this will not be a problem.

These managers have a fallback system, you can configure a plugin to fetch your object if it is not found in the one you are configuring.

Finally, these managers can use this plugin::alias format to access the object with the 'alias' alias created in the 'plugin' plugin.

## The others

Then we have other managers, those who either have no additional functionality or have their own operation.

******

Finally, there are different types of managers for creating objects:

## The indexed handlers

These managers need to have the created objects directly in their file and access them only with their aliases.

## On-site managers.

These managers work like the indexed ones but have the added ability to create the object directly where it will be used, so you don't need to list an object that will only be used once.