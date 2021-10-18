Making your custom commands show on tab is complex to do and would require ChatControl to register the commands, which it does not, in order for it to work in tab. Thanks to @gone-incognito for this tutorial!

There are three ways to make custom commands work in tab, using the file ``commands.yml`` or using a plugin such as [Register Commands](https://github.com/RLNT/spigot-registercommands/releases)

________________________________________

Example: To make a short admin chat command "/ach" that can be tabbed, you can do this three ways,

## Option 1) Skip ChatControl rules completely and just make an alias in ``commands.yml``

> **commands.yml setup**

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - channel send admin $1
```

**NOTE: Using commands.yml to make this alias, will mean the command isn't togglable, instead it will work as follows
``/ach <message>``**

## Option 2) Use ChatControl rules AND create a fake alias in ``commands.yml`` to make your command tabbable 

> **commands.yml setup**

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - say this is a a fake alias for /ahc
```

> **ChatControl rules - commanads.rs setup**
```
# This rule only executes when player is not in the admin channel for reading.
match ^(\/ach)
dont verbose
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when player is in the admin channel for writing.
match ^(\/ach)
before replace [^\u0000-\u007F]+
dont verbose
require channel admin write
then command channel join standard write
then deny
```

ChatControl will always check the rules first before executing the command so if you add the ``then deny`` operator everything will be tabbable and fine. Due to the ``then deny`` operator the alias in commands.yml won't ever execute the "/say" command you put in there as ChatControl will deny it, if ``then deny`` is used in the chatcontrol rule.

NOTE: For commands.yml to make alias commands work in tab, the alias need to be created for a command that already works with tab, that is why /say, is used in this example

## Option 3) Find the two options above too confusing???

> Using this plugin [Register Commands](https://github.com/RLNT/spigot-registercommands/releases), all you need to put in the config for this plugin is as follows

```
commands:
  ach:
    description: Used to talk in admin chat
    usageMessage: /ach
```

Once you restart the server, the command will then work in tab and you can use ChatControl to adjust how the command functions.