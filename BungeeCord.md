Most features such as channels, private messages, nicks, warning points etc. are fully supported on BungeeCord/Velocity. 

That means you can tab-complete player names from the entire network, and manipulate with these player datas with ease. You can even list BungeeCord players using /list command and much more.

Requirements:

* Spigot 1.7.10 or greater.
* MySQL database.
* BungeeCord, Waterfall or Velocity.

### Step 1) Install BungeeControl or VelocityControl.

Install these addons to your BungeeCord/Velocity network to synchronize cross-server communication.

* Get BungeeControl Red from [this link](https://www.builtbybit.com/resources/24248/).
* Get VelocityControl from [this link](https://builtbybit.com/resources/43226/).

### Step 2) Enable MySQL and network

We now require a database connection to synchronize data between your network effectively.

1. Enable database in mysql.yml inside plugins/ChatControlRed folder.
2. Enable network in bungee.yml inside plugins/ChatControlRed folder.
3. Change "Server_Name" in bungee.yml to be unique for each server (see below).

### Step 3) Link Your Server Name

Ensure that your server name on BungeeCord/Velocity equals to the Server_Name key from above so that we can properly link your server.

Example for BungeeCord's config.yml:

![aa](https://i.imgur.com/dSUUnjZ.png)

Example for Velocity's velocity.toml:

![a](https://i.imgur.com/qPFAWp2.png)

### Step 4) Restart!

That's it! Once you've restarted all servers, you should now be able to use network features automatically. Please note that some bungee settings must be manually enabled in settings.yml of ChatControl Red. You can also forward commands to bungee using "then bungeeconsole" in [Rules](Rules) and [Messages](Messages) and "/chc forward" command.