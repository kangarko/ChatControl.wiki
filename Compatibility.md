ChatControl is developed with stability and performance in mind. It has been optimized since 2013 to run as efficiently and flawlessly as possible. Compatibility has always been a challenge, but we aim to support as many systems as it is feasible for us at the time.

## Plugin Dependencies
* **[Vault](https://www.spigotmc.org/resources/vault.34315/)** we use this a lot for prefixes, groups and suffixes in chat formatter, and taking money with "then fine" operator in rules.

## Optional Plugin Dependencies

* **BungeeControl-Red** _(Included inside ChatControl-Red zip file)_. Install this on your BungeeCord if you want to enable BungeeCord features.
* **MySQL Database**. If you use BungeeCord features, you need to have a MySQL database where we synchronize your network's data.
* **[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)** for packet rules (see rules/packet.txt) and preventing tab complete on older MC versions.
* **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** for third party placeholders.There is no warranty on their functionality. Please use {variable} syntax, and not %variable% syntax!
* **[BungeeChatAPI](https://www.spigotmc.org/resources/bungeechatapi.38379/)** required only for very old Minecraft versions. You will see a console error about this when you need this.

## Minecraft Server

There are many variants of Bukkit which all do slightly different things that sometimes may be unexpected. Please view the list below to see if your version is compatible.

For specific Minecraft versions please see below.

| Server Distribution | Compatibility |
|:-:|---|
| Paper | Supported, tested, recommended. |
| Spigot | Supported, tested, recommended. |
| Craftbukkit | Missing libraries, unsupported. |
| Thermos/Cauldron 1.7.10 | Partial support without guaranties. |
| Other derivatives | (on a compatible Minecraft version). ChatControl accesses minimum server's internals and has several safety mechanisms to prevent data loss. It should work, but we recommend you watch your server logs thoroughly for a few days, just to make ensure no issues are raised.|

## Java Version
**Java 8** or newer is required.

The plugin doesn't support Java 15+ at this time.

## Minecraft Version
You can run ChatControl Pro on the following Minecraft versions below. Please note that the `x` stands for any sub-version, for example, 1.16.0 or 1.16.4.

> Many issues are often caused not by Minecraft version, but by incompatible ProtocolLib or other plugins we hook into. Make sure all dependencies are running correctly and are up-to-date.

| Minecraft Version | Compatibility |
|:-:|---|
| 1.16.x | Native. |
| 1.15.x | Native. |
| 1.14.x | Native. |
| 1.13.x | Native. |
| 1.12.x | Native. |
| 1.11.x | Native. |
| 1.10.x | Native. |
| 1.9.x | Native. Rules for books don't work here and below due to missing API. |
| 1.8.x | Native. |
| 1.7.10 | [BungeeChatAPI](https://www.spigotmc.org/resources/38379/) required. |
| 1.6.4 | [BungeeChatAPI](https://www.spigotmc.org/resources/38379/) required. |
| 1.5.2 | [BungeeChatAPI](https://www.spigotmc.org/resources/38379/) required. |
| 1.4.7 | [BungeeChatAPI](https://www.spigotmc.org/resources/38379/) required. Some features are missing. |
| 1.3.2 | [BungeeChatAPI](https://www.spigotmc.org/resources/38379/) required. Some features are missing. |
| 1.2.5 | Limited, contact us if you want to use it. |