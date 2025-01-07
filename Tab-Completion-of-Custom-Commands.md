Making your custom commands you created in rules/commands.rs show via tab completion is easy in ChatControl 11.

Thanks to @TheIntolerant for contributing!

## Solution 1: Use /dummy in the ``commands.yml``
Open the ``commands.yml`` file in the root/server directory and use the "/dummy" command to route your custom command.

```yml
command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  # First example
  staffchat:
  - dummy $1-
  # Second example
  adminchat:
  - channel send admin $1-
```
<br>

### First example
In the first `/staffchat` command, this command has no real command anywhere so we route to it using our /dummy command that does nothing. This is useful when you want ChatControl to manage how that command functions. See below for an example of command.rs rules you could use to do this.
<br><br>

### Second example
In the second, we simply redirect typing `/adminchat` to `/channel send admin <message>` <br>
Nothing more is needed unless you wish for ChatControl to manage this command. <br>
To add rules for this command, go to this location: ``/plugins/ChatControl/rules/command.rs`` <br>
<br><br>

### Reference for how you could set up "/staffchat" in Chatcontrol. <br>
The following needs to be added here ``/plugins/ChatControl/rules/command.rs`` <br>
This allows ChatControl to manage how this command functions.<br>
```
# If the user is WRITING in the STANDARD channel, this rule
# will switch the user to the STAFF channel.
match ^[/]staffchat\b
dont verbose
then warn {prefix_success} You are now writing to the admin channel.
ignore channel staff write
then command channel join admin write
then deny

# If user is WRITING in the STAFF channel, this rule
# will switch the user to the STANDARD channel.
match ^[/]staffchat\b
dont verbose
then warn {prefix_success} You are no longer writing to the admin channel.
require channel staff write
then command channel join standard write
then deny
```

Note: Due to the ``then deny`` operator, the alias in ``commands.yml`` won't ever execute the command you put in ``commands.yml``.<br>
However this is not needed if using the "/dummy" command provided by ChatControl.<br>
**Failure to add ``then deny`` will result in the command from ``commands.yml`` also being executed.**
<br><br><br>

## Solution 2 (Simple to Complex)
Use a third-party plugin, which can "register commands" or create "custom commands". The level of complexity will depend on the plugin you choose to use. Usually, these plugins should register the commands making them work with tab completion! However, it will be up to you to work out if a plugin does this or not by testing it yourself.<br><br>
For example, [CustomCommands](https://www.spigotmc.org/resources/customcommands-new-1-19-tab-completion-in-game-configs-edition.14363/). Please note, this is developed by someone else! If you need help you will need to contact them!


