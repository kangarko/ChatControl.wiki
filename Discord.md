With ChatControl, you can connect your channels to Discord. You can even send any message such as alert staff about ads or misbehavior, or broadcast death messages to any Discord channel!

**Video tutorial below, click the image to watch:**

[![Video tutorial](https://i.imgur.com/rHqj6IZ.png)](https://www.youtube.com/watch?v=8i3vaE6byxY "Click to Watch!")

***

### 1) Enable debug

Set "Debug" key in settings.yml to "[discord]" and restart. This will save you HOURS and print out what is happening to the console. After you are finished with your setup, you can remove the value.

### 2) Install DiscordSRV

Install [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) to get started. **Warn:** DiscordSRV updates frequently and tends to break the API. If you get any errors ask them first.

### 3) Create Bot And Connect DiscordSRV

Configure DiscordSRV as per [this guide](https://www.spigotmc.org/resources/discordsrv.18494/) on its resource page (just scroll below and you will see it).

![joke](https://i.imgur.com/8eeEtFs.png)

The image above may get outdated really fast, please check [this](https://www.spigotmc.org/resources/discordsrv.18494/) link for up to date info on connecting discord.

### 4) Add Channels To DiscordSRV

Copy the channel ID of your channels you want connected. Open up Discord client, right click your channel and select _Copy ID_.

![Copy ID](https://i.imgur.com/uZvFFYT.png)

Now open up config.yml in plugins/DiscordSRV. Insert `, "channel-name": "channel-id"` at the end of Channels or without the initial ',' in case your Channels are empty. This is how multiple connected channels look like:

![discord channels json](https://i.imgur.com/JDCIaZY.png)

### 5) Add Channels To ChatControl

Finally, open settings.yml in ChatControl/ folder, find Integration.Discord.Connected_Channels section and paste the channel ID's there with ChatControl channel names you want connected.

![Link ChatControl](https://i.imgur.com/HXF9SfD.png)

That's it! If you use "then discord" operator in rules, you will need to specify these channel names. They can be different that what you have on Discord.

