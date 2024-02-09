Having every chat message under a single place becomes messy as your server grows. Channels reduce chat spam on big servers noticeably because players are divided into different channels (for example standard channel, help-op channel, trade channel and admin channel) instead of everyone writing on the main server chat.

In other words, channels are chatting rooms where players can talk about different topics, or admins can chat together, with their messages only being visible to other members in the same chat room. 

![channels](https://i.imgur.com/Erxwd5D.png)

**Important**: You can "disable" channels and only have one chat everywhere. See the section below for a tutorial on doing this.

***

## How Channels Work?

By default channels are disabled. You can enable them in "Channels" section of settings.yml. You can also change what command invokes channels if you don't like the default "/channel" and "/ch".

Players can either read or write to channels. Admins can also spy them, but that's covered in another section of this Wiki. Each player can write in 1 channel at a time. You can specify how many channels a player can read, also make this limit different for different [Groups](Groups) such as VIP or staff.

We have an `Join_Read_Old` option that saves you time by automatically making you read a channel when you leave it, or switch it. 

You can also disable Channels completely on certain worlds, that is useful if you have a minigames world where chat is handled by another plugin.

If you have /ignore feature enabled, players will not see messages of players they ignore. Also, vanished players are hidden and prevented from chatting to prevent accidental typing.

You can mute channel for a certain duration with an optional reason, so only administrators will be able to write to it.

Channels fully support [BungeeCord](BungeeCord) and [Discord](Discord). You don't even have to name your Discord channels the same.

Channels can be either:

1. Global: everyone on your server or network sees the message
2. Blocks ranged: everyone in distance near you sees your message
3. World ranged: everyone on your world and connected worlds sees your message
4. Party: everyone in your party such as Factions sees your message (you can also make a party channel have blocks or worlds range!)

### Auto Join

For your convenience, we can automatically join players to channels for writing or reading when they join. The permission to achieve this is as follows:

``chatcontrol.channel.autojoin.{channel}.{mode}`` 


For example, you need to give players `chatcontrol.channel.autojoin.standard.write` and `chatcontrol.channel.join.standard.write` to automatically join them to write to standard channel on join. 

**IMPORTANT**: If players decide to leave the channel you joined them into, we save their preference and won't automatically join them next time their login. To prevent this, take away the `chatcontrol.channel.leave.{channel}` permission for the said channel, so they won't be able to leave it.

**ALSO IMPORTANT** Ensure players have permission to join channels. You either join them into via /channel join or via autojoin permission, otherwise they will lose them on reload or relogin! The permissions for this is `chatcontrol.channel.join.{channel}.{mode}` (replace channel and mode with the proper channel and mode with "read" or "write).

TIP: To understand how auto-join works in-game, set Debug key in settings.yml to [channels-join] and restart.

### Important: Do this if players are getting kicked out of channels:
We periodically check players if they can stay in channels and remove those who no longer have channel join permission or have channels over limit.

Ensure to give them `chatcontrol.channel.join.{channel}.{mode}` permission. Replace {channel} with the channel name, and {mode} with either "read", or "write". 

Also, leave `Show_Tips` options on true in settings.yml. When we remove a player, we then print an informative console message so that you understand why that happened.

### Removing Messages

If you have ProtocolLib installed, there's a way to remove every chat message, even from Discord and BungeeCord. See formats/chat.yml format for the delete part where we invoke a hidden command to achieve this.

### Not Having Channels And Only Having 1 Chat (Classic System)
Previously, in ChatControl Pro, you could turn channels off and only have one chat everywhere. On top of that, you could have your admin and bungee chats. Check out the video below to learn how to achieve the same using our new channels system:

[![Video tutorial](https://i.imgur.com/MtMpN15.png)](https://www.youtube.com/watch?v=EKziLXSjwhY "Click to Watch!")

### Use special character like ! to send message to global/range
Install the following rules to your rules/chat.rs to let a player prepend his message with a specific letter for it to be forwarded to another channel.

````
# Forward any message starting with ! to bungee channel
match ^(\!)(.+)
then command ch send bungee $2
strip colors false
strip accents false
dont verbose
then deny

# Forward any message starting with . to admin channel
match ^(\.)(.+)
then command ch send admin $2
strip colors false
strip accents false
dont verbose
then deny
````

### Creating Channel Toggle
If you'd like to let players toggle between a channel, for example by doing "/admin toggle" they will join/leave the admin channel, you can simply achieve this using our [Rules](Rules) system and the ignore/require channel operators. Here are the two rules from rules/commands.rs file.

````
# This rule only executes when player is not in the admin channel for reading.
match ^(\/admin toggle)
dont verbose
ignore channel admin write
then command channel join admin write
then deny

# This rule only executes when player is in the admin channel for writing.
match ^(\/admin toggle)
dont verbose
require channel admin write
then command channel join standard write
then deny
````

### Channel Commands

#### /ch or /channel
List your channels.

#### /ch join
Join a player to channel. Depending on your settings, your old channel will be switched to reading.

#### /ch leave
Leave a player from channel.

#### /ch send
Send message to channel, even if you're not a part of it.

#### /ch sendas
Send message to channel as someone else.

#### /ch list
List players in channels.

### Custom channel commands

Using our [Rules](Rules) you can create new in-game commands to send channel messages.

For example, typing "!hello everyone" would send this message to "global" channel even if the sender is writing to "standard" channel. To achieve this, paste the following rule to rules/chat.rs:

````
# Send messages starting with "!" to global channel
match ^(\!)(.*)
then command channel send global $2
then deny
dont verbose
````

You can learn about how this rule works in [Rules](Rules).

You can also create a custom channel command using 2 rules that will send channel messages using a custom command like /adminchat or /helpop. Place this to rules/commands.rs:

````
# Catch "/helpop" command and send usage.
match ^/helpop$
dont verbose
then warn &cDescription: Send a message to online staff members.
then warn &cUsage: /helpop <message>
then deny

# Catch "/helpop <message>" and redirect to the helpop channel.
match ^(/helpop) (.*)
dont verbose
then command channel send helpop $2
then deny
````

## Creating Channels

You can create, edit or remove channels in "Channels.List" section of settings.yml. You can remove everything that is in that section when you first install ChatControl.

To add a new channel, simply place it in the "Channel.List" like you see with the standard, admin and global channels below. Writing such key there will create a new channel. Everything inside your channel key is channel configuration.

![Channels section](https://i.imgur.com/gN0zG2Z.png)

### Configuration

We made it extremely clean to configure channels. You only have to type those options you actually will use. Below you find what options are supported.

#### "Format"
The only mandatory option. Represents the style of the message when sent into the channel.

Either type the format directly such as "{player}: {message}" there, or type the name of a [Format](Formats) from your formats/ folder, such as "chat" if your format file is called chat.yml. Formats can have fancy hoverable and clickable parts.

You can use all variables here, see [Variables](Variables).

#### "Format_Console"
Represents how the channel message will look in the console. If you don't specify this, we use the default console formatting from Channels section of settings.yml above.

To hide from console, set it to "none". **Warning**: The only way to hide console log is to cancel the event, which may conflict with DynMap or other plugins. Be careful hiding this!

#### "Format_Discord"
How your message will look on Discord. If not specified, we use default Discord formatting from Channels section of settings.yml above.

To hide from Discord, set it to "none". We only will send it to Discord if you connect your channels to it, see [Discord](Discord) for quick tutorial.

#### "Format_Discord_Webhook_Name"

If Integration.Discord.Webhook key in settings.yml is enabled, this option overrides the name shown on the message, if you want to show a player's prefix here simply set it to "[{player_prefix}] {player_name}" for example.

Example of how this looks like: https://i.imgur.com/JzX2xIx.png

#### "Format_Spy"
How your message will look to spying players. If not specified, we use default Format_Chat from Spy section of settings.yml.

To hide from Discord, set it to "none". You can use "@noprefix " before the format to not use the Spy prefix from that section, and use {channel} variable to get the channel name player is chatting from, to show for the spying player.

#### "Range"
How far in blocks around player should others see the message? 

To make the range per-world, set it to "*", otherwise set it to a number such as "50" that would be 50 blocks around the sender.

Staff with `chatcontrol.bypass.range` permission will reach everyone on all worlds.

Players with `chatcontrol.bypass.range.world` will reach everyone on the same world and linked worlds.

#### "Range_Worlds"

If "Range" is set to "*", which means everyone on world sees the message, this is a list of worlds that are connected where players chat together.

#### 'Min_Players_For_Range'
The minimum online players to enable ranged chat. I.e. if the value is 20, then if there is 0-19 players, global chat will be used.

#### "Party"
This option will make channel messages only go to players in the same party of a third party plugin. You can combine this option with Range.

Available parties are:
* factions-faction: Factions, FactionsUUID or FactionsX players in the same faction.
* plotsquared-plot: PlotSquared players in the same plot.
* towny-town: Towny players in the same town.
* towny-nation: Towny players in the same nation.
* towny-ally: Towny players in the same ally.
* mcmmo-party: mcMMO players in the same party.
* lands-land: Lands players in the same land.

We also support BentoBox and all SkyBlock/SkyGrid/etc. plugins which use it. The way those variables work is very simple: we will show the chat message to all recipients who are on the same island as the sender, and **have the same, or higher, rank as the sender**. Ranks are listed from the lowest one to highest one.

* bentobox-island-visitor: Sender and recipient at least have Visitor rank on the same island.
* bentobox-island-coop: Sender and recipient at least have Coop rank on the same island.
* bentobox-island-trusted: Sender and recipient at least have Trusted rank on the same island.
* bentobox-island-member: Sender and recipient at least have Member rank on the same island.
* bentobox-island-subowner: Sender and recipient at least have Subowner rank on the same island.
* bentobox-island-owner: Sender and recipient at least have Owner rank on the same island.
* bentobox-island-mod: Sender and recipient at least have Mod rank on the same island.
* bentobox-island-admin: Sender and recipient at least have Admin rank on the same island.

#### "Message_Delay"
How long should players write between each messages to this channel? E.g. "2 seconds". This overrides Anti_Spam.Chat.Delay from settings.yml section below Channels. If not set, we use the Anti_Spam option.

This supports [Groups](Groups) so VIP players or staff can type faster. Discord is also supported.

#### "Bungee"
A true/false value goes here. Shall we send channel data over BungeeCord? This will then broadcast the message on all servers having a channel with the same name. If this is not set, uses the global setting from Integration section of settings.yml

#### "Sound"
Plays a sound to all channel participants except the sender.
Format: sound_name, volume (float, from 0.0F to 1.0F), pitch (float, from 0.0F to 1.0F)
For all available sounds, see https://mineacademy.org/sounds

#### "Discord_Channel_Id"
The ID of your [Discord](Discord) channel you want this channel to be linked with.

#### "Cancel_Event"
A true/false option. Set to true if you want this channel to be hidden from DynMap or other plugins. You may need adjusting https://github.com/kangarko/ChatControl-Red/wiki/Listener-Priorities