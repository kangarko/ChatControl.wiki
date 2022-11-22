Thanks to @TheIntolerant, for this tutorial!

Making your custom commands show via tab-completion is complex to do and would require ChatControl to register the commands, which it does not, in order for it to work with tab-completion.

There are three ways to make custom commands work in tab-completion, using the file ``commands.yml`` or using a third party plugin (such as [CustomCommands](https://www.spigotmc.org/resources/customcommands-new-1-19-tab-completion-in-game-configs-edition.14363/)).

________________________________________

Example: To make a short admin chat command "/ach" that can be tabbed, you can do this three ways,

*For commands to start working via tab completion, a full server restart is required after making these changes.

________________________________________

## Option 1) Only use "commands.yml" to make a command alias.

##### ``commands.yml`` setup shown here.

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - channel send admin $1-
```

**NOTE: Using commands.yml to make this alias, will mean the command isn't togglable, instead it will work as follows**
``/ach <message>`` to send a message to the admin channel.

________________________________________

## Option 2) Use ChatControl rules AND "commands.yml"
Here, the command we are making is a toggle command for the admin channel - ``/ach``

1) ``commands.yml`` setup shown here

*The command here has to be a real command otherwise this won't work!*

```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - say fake alias
```
Note: "/say fake alias" will get overwritten by chatcontrol!

2) ChatControl rules - commanads.rs setup**
```
# This rule only executes when the player 
# is not in the admin channel for reading.
match ^(\/ach)\b
dont verbose
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when the player
# is in the admin channel for writing.
match ^(\/ach)\b
dont verbose
require channel admin write
then command channel join standard write
then deny
```

Due to the ``then deny`` operator, the alias in commands.yml won't ever execute the "/say" command you put in there. Since ChatControl will deny it if you add ``then deny`` inside the ChatControl rule.

NOTE: To make commands work with tab-completion using commands.yml the alias NEEDS to be created for a command that already works with tab-completion. That is why /say is used in this example as that is a vanilla command in Minecraft itself.

________________________________________

## Option 3) Use a third-party plugin to make

You will need to use a third-party plugin to register the command. 

For example, you could use this plugin [CustomCommands](https://www.spigotmc.org/resources/customcommands-new-1-19-tab-completion-in-game-configs-edition.14363/) 

**NOTE** This plugin is developed by someone else! If you need help you will need to contact them!
