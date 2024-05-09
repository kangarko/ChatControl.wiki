ChatControl is developed with stability and performance in mind. It has been optimized since 2013 to run as efficiently and flawlessly as possible. Compatibility has always been a challenge, but we aim to support as many systems as it is feasible for us at the time.

## Incompatibilites

* Any plugin canceling chat event and sending custom formatted messages (i.e. InteractiveChat) - either disable that feature in that plugin or in ours, you can't use both for chat formatting. Not our fault, Bukkit does not let us send interactive components in its outdated chat event so anyone willing has to cancel the event and manually send clickable/hoverable msgs to all players.

## Plugin Dependencies

**Required plugins:**

* **[Vault](https://www.spigotmc.org/resources/vault.34315/)** we use this for player prefix, group and suffix, LuckPerms integration, and taking money with "then fine" operator in rules.
* Any permissions plugin, otherwise chat formatting won't work. 

**Recommended plugins:**
* **[AntiPopup](https://www.spigotmc.org/resources/103782/)** prevents chat reporting "feature" added in 1.19 to collect private data such private messages and send them to Microsoft to punish you for thought crimes for different views than those forced upon by the global narrative.

**Supported plugins:**

* See [this](Hooks) page please.

## Folia
We support Folia. Please install ProtocolLib alongside ChatControl. Note that, due to it being in an early development stage, some ChatControl features might not work.

## BungeeCord
**Support for BungeeCord requires the BungeeControl Red plugin, [Download Here](https://www.builtbybit.com/resources/24248)**. 

Install BungeeControl Red on your BungeeCord server and keep ChatControl on your Spigot/Paper servers.
**BungeeControl Red requires MySQL database**. If you use network features, you need to have a MySQL database where we synchronize your network's data.

## Velocity
**Support for Velocity requires the VelocityControl plugin, [Download Here](https://builtbybit.com/resources/43226)**. 

Install VelocityControl on your Velocity server and keep ChatControl on your Spigot/Paper servers.
**Velocity requires MySQL database**. If you use network features, you need to have a MySQL database where we synchronize your network's data.

## Minecraft Server

There are many variants of Bukkit which all do slightly different things that sometimes may be unexpected. Please view the list below to see if your version is compatible.

For specific Minecraft versions please see below.

| Server Distribution | Compatibility |
|:-:|---|
| Paper | Officially tested and supported. |
| Folia | Beta support for core features only. |
| Spigot, Purpur, UniverseSpigot, PandaSpigot, JesusSpigot, and others | Untested. ChatControl accesses minimum server's internals and has several safety mechanisms to prevent data loss. It should work, but we recommend you watch your server logs thoroughly for errors for 1-2 days. **When having issues, always test on Paper first before opening a ticket to save our time. We don't have the capacity to test our software on dozens of niche forks.** |
| Craftbukkit | Supported for Minecraft <1.16. For newer versions, use Paper. |
| Thermos/Cauldron 1.7.10 | Partial support for core faetures. |

## Java Version
**Java 8 or greater. Running Java 11+ on Minecraft older than 1.16 requires [LibraryHelper](https://mineacademy.org/libraryhelper) plugin.**

## MySQL driver (optional)
If you decide to use MySQL or MariaDB - Your database need to support the "utf8mb4" charset (use utf8mb4_unicode_520_ci) otherwise it can not work with non-English letters such as emoji.

## Minecraft Version
You can run ChatControl Pro on the following Minecraft versions below. Please note that the `x` stands for any sub-version, for example, 1.20 or 1.20.5.

> Many issues are often caused not by Minecraft version, but by incompatible ProtocolLib or other plugins we hook into. Make sure all dependencies are running correctly and are up-to-date.

| Minecraft Version | Compatibility |
|:-:|---|
| 1.20.x | Native. |
| 1.19.x | Native. |
| 1.18.x | Native. |
| 1.17.x | Native. |
| 1.16.x | Native. |
| 1.15.x | Native. [LibraryHelper](https://mineacademy.org/libraryhelper) required for Java 11+ here and below. |
| 1.14.x | Native. |
| 1.13.x | Native. |
| 1.12.x | Native. |
| 1.11.x | Native. |
| 1.10.x | Native. |
| 1.9.x | Native. Rules for books don't work here and below due to missing API. |
| 1.8.x | Native. |
| 1.7.10 | [BungeeChatAPI](https://bitbucket.org/kangarko/bungeechatapi/downloads/) required. BungeeCord may or may not work here and below. |
| 1.6.4 | BungeeChatAPI required. |
| 1.5.2 | BungeeChatAPI required. |
| 1.4.7 | BungeeChatAPI required. |
| 1.3.2 | BungeeChatAPI required. |
| 1.2.5 | Please follow installation guide [here](http://mineacademy.org/oldmcsupport). |