Thanks to @TheIntolerant, for this tutorial!

Making your custom commands show via tab-completion is complex to do and would require ChatControl to register the commands, which it does not, in order for it to work with tab-completion.

There are three ways to make custom commands work in tab-completion, using the file ``commands.yml`` or using a plugin such as [CustomCommands](https://www.spigotmc.org/resources/customcommands-new-1-19-tab-completion-in-game-configs-edition.14363/)

________________________________________

Example: To make a short admin chat command "/ach" that can be tabbed, you can do this three ways,

*For commands to start working in tab-completion, a full server restart is required.*

________________________________________

## Option 1) Skip ChatControl rules completely and just make an alias in ``commands.yml``

> **commands.yml setup**

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - channel send admin $1-
```

**NOTE: Using commands.yml to make this alias, will mean the command isn't togglable, instead it will work as follows
``/ach <message>``**

________________________________________

## Option 2) Use ChatControl rules AND create a fake alias in ``commands.yml`` to make your command tabbable 

> **Step 1) commands.yml setup**

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - say fake alias
```
Note: "/say fake alias" will get overwritten by chatcontrol!

> **Step 2) ChatControl rules - commanads.rs setup**
```
# This rule only executes when player is not in the admin channel for reading.
match ^(\/ach)$
dont verbose
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when player is in the admin channel for writing.
match ^(\/ach)$
before replace [^\u0000-\u007F]+
dont verbose
require channel admin write
then command channel join standard write
then deny
```

ChatControl will always check the rules first before executing the command so if you add the ``then deny`` operator everything will be tabbable with this setup and the alias command won't get executed. 

Due to the ``then deny`` operator, the alias in commands.yml won't ever execute the "/say" command you put in there. Since ChatControl will deny it if ``then deny`` is used in the chatcontrol rule.

NOTE: To make commands work with tab-completion using commands.yml the alias NEEDS to be created for a command that already works with tab-completion. That is why /say, is used in this example as that is a command in minecraft itself.

________________________________________

## Option 3) Find the two options above too confusing???

> You will need to use a third-party plugin to register the command. For example, you could use this plugin [Register Commands](https://github.com/RLNT/spigot-registercommands/releases), which all you need to put in the config for this plugin is as follows

```
commands:
  ach:
    description: Used to talk in admin chat
    usageMessage: /ach
```

Once you restart the server, the command will then work in a tab and you can use ChatControl to adjust how the command functions. So inside your command.rs file, you may want to add something like:

```
# This rule only executes when player is not in the admin channel for reading.
match ^(\/ach)$
dont verbose
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when player is in the admin channel for writing.
match ^(\/ach)$
before replace [^\u0000-\u007F]+
dont verbose
require channel admin write
then command channel join standard write
then deny
```