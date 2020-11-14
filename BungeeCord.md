Most features such as channels, nicks, warning points etc. are supported on BungeeCord. That means you can tab-complete player names from the entire network, and manipulate with these player datas with ease.

You can even list BungeeCord players using /list command we have.

Requirements:

* Spigot 1.7.10 or greater.
* MySQL database.
* BungeeCord or Waterfall.

Below is a tutorial on setting up BungeeControl.

### Step 1) Install BungeeControl

BungeeControl synchronizes our BungeeControl communication.

Get BungeeControl from [this](https://www.spigotmc.org/resources/bungeecontrol-bungeecord-only.13079/) link and place it to your BungeeCord server. DO NOT install this on Spigot, it is a bungee-only plugin.

### Step 2) Enable MySQL and BungeeCord

We now require a database connection to synchronize data between your network effectivelly.

Open settings.yml of ChatControl for all servers you want to connect, and enable MySQL in the like-named section. Then navigate to Integrations.BungeeCord and enable it.

### Step 3) Change your server.name

Finally, open server.properties file in your root server folder and ensure the "server-name" key equals the name of the server specified in config.yml of BungeeCord:

![config](https://i.imgur.com/ODRPHjI.png)

### Step 4) Restart!

That's it! After you restart the server, you should now be able to tab-complete player names across BungeeCord, and use them in your /chc and /channel commands. You'll also be able to forward commands to bungee using "then bungeeconsole" in [Rules](Rules) and [Messages](Messages) and "/chc forward" command.