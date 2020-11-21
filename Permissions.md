Here you can view all permissions this plugin supports. We recommend using LuckPerms or PermissionsEx (for older Minecraft versions) as a permission plugin, as these have proven stability over the many years of their course.

***

**TIP: If you are an operator or have the "*" permission and would like something not to apply for you**, simply give yourself that as a negative permission. For example to stop yourself from automatically joining into channels, give yourself "-chatcontrol.channel.autojoin.*" permission. If you have LuckPerms, that would be "chatcontrol.channel.autojoin.*" permission with a value of "false".

One of the best parts about ChatControl is that, you can view the required permission directly within the error message when you attempt to execute a command you don't have access to.
![Permission](https://i.imgur.com/9srxNEm.png)

### TIP: Channel Permissions
You can read more about channel permissions here: https://github.com/kangarko/ChatControl-Red/wiki/Channels#auto-join.

## Permissions list

To list all permissions ChatControl has to offer, type "/chc perms". We moved our permissions list to the game because it was harder to maintain it here, and we can also show what permissions you have when you run this command in game.

![/chc perms](https://i.imgur.com/W4UTeIV.png)

You can also view the required permission directly in the error message when you attempt to execute a command you don't have access to.

## Permissions True By Default

Some permissions are given to everyone by default, even non-OPs and basic players. These are:

* **chatcontrol.receive.announcer** See messages you announce via /chc announce command.
* **chatcontrol.soundnotify** Tag players such as "Hey @kangarko" that uses the Sound Notify feature that will make the tag colorful and send a sound to the tagged player.
* **chatcontrol.chat.read** See chat messages.
* **chatcontrol.chat.write** Write chat messages.

## Permissions False By Default

Some permissions are taken away by default, even that OPs won't have them (you have to see how that performs with your permission plugin).

* **chatcontrol.spy.autoenable** We disable players starting to spy everything when they join, by default.
* **chatcontrol.bypass.range.world** Even if you have "chatcontrol.bypass.range" we still prevent you from chatting across the entire world, if your channel has a Range option. That means you need to give yourself this permission explicitly to chat over your entire world and other connected worlds.

## BungeeControl Permissions

Here are some extra permissions for [BungeeControl](https://www.spigotmc.org/resources/13079/), which is a bungee-only plugin allowing ChatControl cross-server communication.

````yml
Perm: chatcontrol.silence.join
Info: Hide the join message when the player joins on another server.

Perm: chatcontrol.silence.leave
Info: Hide the leave message when the player leaves from another server.

Perm: chatcontrol.silence.switch
Info: Hide the switch message when the player goes from one server to another.
````
