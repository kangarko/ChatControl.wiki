With ChatControl, you can connect your channels to Discord. You can even send any message such as alert staff about ads or misbehavior, or broadcast death messages to any Discord channel!

**Video tutorial below, click the image to watch:**

[![Video tutorial](https://i.imgur.com/rHqj6IZ.png)](https://www.youtube.com/watch?v=8i3vaE6byxY "Click to Watch!")

### A special note on BungeeCord

If you have BungeeCord enabled, and your channel has Discord on, we will send it both to BungeeCord and to Discord. If the other server has DiscordSRV installed, it will not send it to Discord to avoid duplication.

If however, you send a message from a server on your network which lacks DiscordSRV but the channel has Discord enabled, it will try to find another network server which has **Integration.Discord.Forward_From_Bungee** on true in settings.yml and DiscordSRV installed and try forwarding the message to Discord through that server.

### Important: If you want rules and filtering for your Discord, the @ mentions or your other Discord plugin may not work.

When you send a message to Discord, by default we have to unsend it and send it again through our own system. This is because Discord doesn't let developers to edit messages sent by other players. This makes filtering functional but poses some limitations. You can turn this off in Integration section of settings.yml, see:

![a](https://i.imgur.com/TKaANEK.png)

***

### 1) Enable debug

Set "Debug" key in settings.yml to "[discord]" and restart. This will save you HOURS and print out what is happening to the console. After you are finished with your setup, you can remove the value.

### 2) Install DiscordSRV

Install [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) to get started. **Warn:** DiscordSRV updates frequently and tends to break the API. If you get any errors ask them first.

### 3) Create Bot And Connect DiscordSRV

Configure DiscordSRV as per [this guide](https://www.spigotmc.org/resources/discordsrv.18494/) on its resource page (just scroll below and you will see it).

![joke](https://i.imgur.com/8eeEtFs.png)

**NOTICE:** The image above may get outdated really fast, please check [this](https://www.spigotmc.org/resources/discordsrv.18494/) link for up to date info on connecting discord.

### 4) Add Channels To DiscordSRV

Copy the channel ID of your channels you want connected. Open up Discord client, right click your channel and select _Copy ID_. 

![Copy ID](https://i.imgur.com/uZvFFYT.png)

Now open up config.yml in plugins/DiscordSRV. Insert `, "channel-name": "channel-id"` at the end of Channels or without the initial ',' in case your Channels are empty. **Use the exact channel names as you have on Discord.** This is how multiple connected channels look like:

![discord channels json](https://i.imgur.com/JDCIaZY.png)

### 5) Add Channels To ChatControl

Finally, open settings.yml in ChatControl/ folder, find Integration.Discord.Connected_Channels section and paste the channel ID's there with ChatControl channel names you want connected. **Use the channel names you have installed on ChatControl, which may be different than those on Discord.**

![Link ChatControl](https://i.imgur.com/HXF9SfD.png)

### 6) Enable Discord for channels or rules

Now simply locate channels where you want Discord connected, place the Discord key there and set it to true:

![a](https://i.imgur.com/w3hUo15.png)


You can also use the "then discord" operator in [Rules](Rules), such as "then discord admin Hello world!". Specify the channel name that equals to the one from settings.yml from step 5. This can be different that what you have on Discord.

