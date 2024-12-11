Thanks to @TheIntolerant, for this tutorial!

Making your custom commands show via tab completion is complex and would require ChatControl to register the commands, which it does not do!

Here I will show three ways to make custom commands work in tab completion. Please note that for commands to start working via tab completion, a full server restart is required after making these changes.

<br><hr>
In these examples we are going to make a short admin chat command "/ach" that can be tabbed, you can do this three ways. 
<hr><br>


## Solution 1 (Easy)
### Use "commands.yml" to create a custom command.<br><br>
In this example, we are making a command to chat in the admin channel.<br>
The command is ``/ach <message>``
<br><br><br>
*For togglable commands, see Solution 2, as it is not possible to make these types of commands in "commands.yml" alone.*

<br><br>
### Step 1.
Open the ``commands.yml`` file in the root/server directory.
This is where you will make your custom command.
<br><br>
### Step 2.
Once you have opened the file add the custom command under ``aliases``, then place the actual command below. <br>
In this example our actual command is ``/channel send admin <message>``
<br><br>
See here for an example!
```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - channel send admin $1-
```

<br><hr>

## Solution 2 (Advanced)
### Use "commands.yml" to create a custom command BUT ChatControl controls how the command functions.<br><br>

In this example, we are making a togglable command for the admin channel, which will switch users between two channels.<br>
The command is ``/ach``
<br><br><br>

### Step 1.
Open the ``commands.yml`` file in the root/server directory.
This is where you will make your custom command.
<br><br>

### Step 2.
Once you have opened the file add the custom command under ``aliases``, then add a random command under the custom command.<br>
Ensure the "random command" is already registered, we recommend using a vanilla command such as ``/minecraft:say`` or ``/say`` etc.
<br><br>
See here for an example!
```
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  ach:
  - minecraft:say fake alias
```
Note: ``/minecraft:say fake alias`` will get overwritten by ChatControl!
<br><br>

### Step 3.
Open the ``/plugins/ChatControlRed/rules/command.rs`` file and add the following.

```
# This rule only executes when the player 
# is not in the admin channel for reading.
match ^[/]ach\b
dont verbose
then warn You are now writing to the admin channel!
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when the player
# is in the admin channel for writing.
match ^[/]ach\b
dont verbose
then warn You are no longer writing to the admin channel!
require channel admin write
then command channel join standard write
then deny
```

Due to the ``then deny`` operator, the alias in commands.yml won't ever execute the "/say" command you put in there. Since ChatControl will deny it if you add ``then deny`` inside the ChatControl rule.

NOTE: To make commands work with tab-completion using commands.yml the alias NEEDS to be created for a command that already works with tab-completion. That is why /say is used in this example as that is a vanilla command in Minecraft itself.

<br><br><br><hr>

## Solution 3 (Advanced)
### Use a third-party plugin, which can "register commands" or create "custom commands".<br><br>

In most cases, these plugins should register the commands making them work with tab completion! However, it will be up to you to work out if a plugin does this or not by testing it yourself.

For example, [CustomCommands](https://www.spigotmc.org/resources/customcommands-new-1-19-tab-completion-in-game-configs-edition.14363/). Please note, this is developed by someone else! If you need help you will need to contact them!


