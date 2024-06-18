We are not the only plugin monitoring your chat and game behavior. To prevent conflicts, Bukkit came up with a priority system from lowest to highest. Plugins listening to chat at lowest priority come first. They can change the recipients, the message, or even cancel the chat sending. 

Then, a plugin with higher priority can change it back, or even uncancel it. There are six priorities in Bukkit that are called in the following order:

   1. LOWEST
   2. LOW
   3. NORMAL
   4. HIGH
   5. HIGHEST
   6. MONITOR

Example:

If we have three plugins enabled; one is a basic area protection plugin, one is a fancy plugin using signs, and another is a logging plugin. The protection plugin listens on Priority.LOWEST. It says they can't place blocks in this area, and cancels the event. The fancy sign plugin listens on Priority.NORMAL. It says they can place signs here, and uncancels the event. The log plugin listens on Priority.MONITOR. It sees that the event was actually allowed, and logs it.


## IMPORTANT REGARDING PAPER 1.19+
Paper has added a modern chat event which is called after the old chat event. This introduces a lot of incompatibilities with other plugins and effectively doubles the amount of priorities above.

To mitigate this, we added a toggle to disable listening on this event at the Modern_Chat_Listener key in settings.yml. 

Remember, as a general rule of thumb, ChatControl need to come FIRST (meaning lowest priority and old chat event) to edit and cancel the message. If the other plugin comes before us (such as DiscordSRV) it will still send your message to your Discord even if ChatControl cancels it. To fix this, you need to play with this option, as well as play with different priorities. Congratulations to Paper team for wasting your time :/

## Issues With Other Plugins & Fix Them

Common issues involve that ChatControl modifies the chat before the other plugin, or after it. You can edit the priorities in ChatControl manually and find a suitable combination.

You can change our chat priority by changing the **Chat_Listener_Priority** key in settings.yml.

![setting option](https://i.imgur.com/hEuSrAe.png)

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) NB: **You must restart the server after changing the priority to take changes!** ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

### Towny / Factions / Plots Squared

For the most servers, you will need to experiment with the values to find a suitable combination that works for you. One user has reported following configuration working well with `FactionsChat`:

    Chat_Listener_Priority: LOWEST

### Punishment plugins, for example: LiteBans
If players can speak even when muted, it means that ChatControl listens to the chat event before the plugin that mutes your players, and thus allow them to speak anyway.

Users have reported that changing the **Formatter** priority to **HIGH** have fixed the issue.

You may experiment with different values (LOWEST, LOW, NORMAL, HIGH, HIGHEST and also MONITOR) to find a combination that works with your other plugins.

### Denizen
Use the following settings to allow the Citizens2-Addon Denizen to catch chat-triggers for its scripts.

    Chat_Listener_Priority: HIGH