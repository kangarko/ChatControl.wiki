A variable (placeholder) is a message in brackets `{}`, which is replaced by the actual data. Example: {player} is replaced with the player name. ChatControl supports thousands of placeholders and you can even create your own ones!

**Note**: When using LuckPerms, to avoid double prefixes, we suggest you use {luckperms_prefix} from PlaceholderAPI plugin instead of {pl_prefix} from Vault.

For a tutorial on variables in variables/ folder, see [JavaScript Variables](JavaScript-Variables).

> TIP: Use "/chc info variable <message>" to test different variables in a demo message.

**Warning:** We may lowercase placeholders for performance reasons. If your PlaceholderAPI contains a variable with Uppercased Letters that doesn't work, try writing it in all lower space: Such as {VotingPlugin_alltimetotal} to {votingplugin_alltimetotal}

## Native Variables

By default we support the following variables almost everywhere. If you need more, install PlaceholderAPI or MVdWPlaceholderAPI.

Sometimes we provide more variables than the ones above, such as {message} when there's a message to replace. We can't enumerate them all here because they are different for channels etc., but please see the config files and you'll see them easily.

| SimpleClan Variables 1 | SimpleClan Variables 2 |
|---|---|
| {player} or {player_name} | Dude's name. |
| {tab_name} | Player's list name. |
| {display_name} | Player's display name. |
| {nick} or {player_nick} | Player's nick, or name if no nick. |
| {player_prefix} | Vault plugin: Player's prefix. |
| {player_suffix} | Vault plugin: Player's suffix. |
| {player_group} | Vault plugin: Player's group name from your permissions plugin. |
| {player_primary_group} | Vault plugin: Player's primary permission group. |
| {town} | Towny plugin: Player's town, if any. |
| {nation} | Towny plugin: Player's native, if any. |
| {faction} | Factions, FactionsUUID or FactionsX: Player's faction, if any. |
| {player_vanished} | Returns true or false if the player is vanished. |
| {player_newcomer} | Returns true or false if the player is a [Newcomer](Newcomer). |
| {country_code} | MAY BLOCK THE MAIN THREAD: Looks up player's country code from his IP. |
| {country_name} | MAY BLOCK THE MAIN THREAD: Looks up player's country name from his IP. |
| {region_name} | MAY BLOCK THE MAIN THREAD: Looks up player's region name from his IP. |
| {isp} | MAY BLOCK THE MAIN THREAD: Looks up player's isp from his IP. |
| {world} | Player's world name. Multiverse-Core aliases are supported. |
| {health} | Player's health. |
| {location} | Player's full location. |
| {x}, {y} and {z} | Player's location points. |
| {ip_address} | Player's IP address. |
| {sender_is_player} | Return true/false depending if player is not console and not discord. |
| {sender_is_console} | Return true/false depending if player is console. |
| {sender_is_discord} | Return true/false depending if player is from Discord. |
| {timestamp} | A time formatted according to your Timestamp_Format key in settings.yml |
| {timestamp_short} | A time formatted in dd.MM.yyy HH:mm format. |
| {chat_line} | A simple chat line. |
| {chat_line_smooth} | A smooth chat line. |
| {server_name} | The "server-name" key from server.properties |
| {nms_version} | (Advanced) The NMS package number such as 1_16R1 |
| {label} | Return our main command label. |
| {plugin_prefix} | Return the Prefix key from your settings.yml |
| {info_prefix} or {prefix_info} | Return the info prefix from your localization. |
| {success_prefix} or {prefix_success} | Return the success prefix from your localization. |
| {warn_prefix} or {prefix_warn} | Return the warn prefix from your localization. |
| {error_prefix} or {prefix_error} | Return the error prefix from your localization. |
| {question_prefix} or {prefix_question} | Return the question prefix from your localization. |
| {announce_prefix} or {prefix_announce} | Return the announce prefix from your localization. |

## The Plus Letter And Trailing Space Removal

Everyone knows how frustrating is to end up with trailing spaces if you want to show a factions prefix but a player doesn't have any faction `[VIP] ⠀kangarko: Hi!`.

That's why we made all variables support the "+" operators in front, or at the end of them. Even PlaceholderAPI variables are supported. 

By adding the + at the end or the start of a variable, such as "{player_group+}", we only add an extra space after it if there's an actual variable set. If there is no variable, you will not end up with a trailing space.
