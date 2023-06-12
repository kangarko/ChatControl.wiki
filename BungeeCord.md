Most features such as channels, private messages, nicks, warning points etc. are supported on BungeeCord. That means you can tab-complete player names from the entire network, and manipulate with these player datas with ease.

You can even list BungeeCord players using /list command we have.

Requirements:

* Spigot 1.7.10 or greater.
* MySQL database.
* BungeeCord or Waterfall.

Below is a tutorial on setting up BungeeControl.

### Step 1) Install BungeeControl Red

BungeeControl synchronizes our BungeeControl communication.

Get BungeeControl from [this link](https://www.mc-market.org/resources/24248/) and place it to your BungeeCord plugins/ folder. DO NOT install this on Spigot, it is a BungeeCord-only plugin.

### Step 2) Enable MySQL and BungeeCord

We now require a database connection to synchronize data between your network effectively.

Open the ChatControl settings.yml file for all the servers you want to connect, and enable MySQL in the like-named section. Then navigate to Integration.BungeeCord and enable it.

### Step 3) Change your server.name

Finally, open server.properties file in your root server folder and ensure the "server-name" key equals the name of the server specified in your BungeeControl's settings:

![config](https://i.imgur.com/ODRPHjI.png)

### Step 4) Restart!

That's it! Once you've restarted the servers, you should now be able to tab-complete player names across BungeeCord, and use them in your /chc commands and /channel commands. You'll also be able to forward commands to bungee using "then bungeeconsole" in [Rules](Rules) and [Messages](Messages) and "/chc forward" command.