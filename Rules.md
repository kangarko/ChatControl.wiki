Rules are regular expressions tested against every message and, when matched, they can execute numerous operators you define. The rules/ folder contains files for all aspects of the game, with rules in the global file being applied for everything. 

You can remove/edit everything in rules/ as you wish. We apply rules from top to bottom order.¨

Rules are not only used to match [advertisements](https://mineacademy.org) in messages, swear words and other prohibited stuff, but so much more. You can send custom messages based on player chat or command output and replace 10s of other plugins with our unique rules system.

## Groups

You can bulk the operators below together in groups.rs file and then use `group <group name>` to run them from multiple rules. That way, you can deal with of 100s swear words easily without having to copy-paste operators under every rule.

## Imports

Every rule .rs file can import rules from other rs files (except from groups.rs) by using the follow operator below. You can add multiple operators if you wish, but you cannot create your own files.

`@import <rule type>`

## Regular expression group captures

The plugin supports regex capturing groups and it is possible to refer to them in other operators with `$<number>`. TIP: If the `$1` is not displaying relevant information, use `$0` instead.

Don't forget to define groups by `()` brackets in your matching expressions!

Example:
````
match (You are being teleported to) (.*)
then rewrite You have been moved to . Do /spawn to get back.
````

## Operators:
For operators, the `<>` parameters are must-have whereas the `[]` ones are optional.

### `match <regular expression>`
This is the core fundamental of every rule. A player’s message will be tested against the given regular expression and, when matched, the rule’s operators will be executed.

You can put plain-English words into it or regular expressions. Use regex101.com to test them first.

Example:
````
match bitch
match b(i|!)tch
````

### `name <rule name>`
Give a rule a name that you can later use in alert messages or in groups with the `{rule_name}` variable.

Example:
````
name ip
````

### `group <group name>`
Assign a group to the rule. Multiple rules can have the same group to share operators into, so can easily block e.g. 100s of swear words and execute the same actions for all of them using a single group. Configure groups in rules/groups.rs file.

Example:
````
group advertisement
````

### `before replace <regex> [with <replacement>]`
A regular expression used to match the message, similar to "match". However, this is applied before the match and the message that will be evaluated is edited for the match. 

You can specify the "with" parameter that will edit the message before it will be evaluated against the match with the given replacement. If you do not specify this, we will simply strip out the matched part of the message before matching it with the main "match" operator.

This is used to "prepare" messages for advertisement filters, where we remove some letters from players’ messages they typically use to bypass the filter before matching it.

Example:
````
before replace dot|\[|\]|\{|\}|\(|\) with .
before replace [\(\[\]\)]|\s*
````

### `require perm <permission> [message]`
An optional permission that, if set, will make the rule only execute if the sender has it. You can also specify what message will be sent to the player if he lacks the permission.

Example:
````
require chatcontrol.rule.special
require chatcontrol.rule.special {error_prefix} You lack the ‘{permission}’ for this action.
````

### `require script <javascript returning a boolean>`
An optional JavaScript that must return true/false. The rule will only be executed if it returns a value of true. You can use "player" or "sender" variable to get the sender’s instance, or use `{syntax_name}` variables to get strings.

Warning: JavaScript knowledge is required to program the script. We currently don’t have the capacity to do so we don’t offer help with creating your own scripts.

Example:
````
require script {sender_is_player}
require script player.getHandle().ping > 10
````

### `require world <world name>`
If sender is not within any of the given world(s), ignore the rule. Use | to separate multiple worlds to ignore.

Example:
````
require world flat
require world flat|flat_nether
````

### `require region <region name>`
If sender is not within any of the given region(s), ignore the rule. Use | to separate multiple regions to ignore.

Example:
````
require region warzone
require region warzone|peacezone
````

### `ignore perm <permission>`
A permission the sender will have to bypass the rule.

### `ignore string <regular expression>`
Optional regular expression that, if matched against the part of the whole message being matched, it will be ignored.

Useful when matching "ass" but you want to ignore "grass" from being matched. You can use the | letter from regular expressions to ignore multiple words.

Example:
````
ignore string grass|glass
````

### `ignore type <chat/command/sign/book/anvil>`
If your rule is in global.rs file, you can specify what kinds of places you want this rule to ignore. Use | to separate multiple values.

Example:
````
ignore type chat
ignore type sign|book|anvil
````

### `ignore script <javascript returning a boolean>`
See "require script", except that, if this script here returns true, the rule will not be applied.

### `ignore command <command>`
Ignore the given command labels. Use | to separate multiple labels to ignore.

Example:
````
ignore command /register|/reg|/r
````

### `ignore gamemode <survival/creative/adventure/spectate>`
If sender has the given gamemode, the rule will not apply for him. You can use | to specify multiple gamemodes to ignore.

Example: 
````
ignore gamemode creative
ignore gamemode adventure|spectate
````

### `ignore world <world name>`
If sender is in the given world, bypass the rule. Use | to separate multiple worlds to ignore.

Example:
````
ignore world anarchy
ignore world anarchy|anarchy _nether|anarchy _the_end
````

### `ignore region <region name>`
If sender is the given region(s), bypass the rule. Use | to separate multiple regions to ignore.

Example:
````
ignore region warzone
ignore region warzone|peacezone
````

### `ignore channel <channel names>`
Only applied from chatting – when sender sent the message from a certain chat channel, ignore the rule. Use | to separate multiple channels.

Example:
````
ignore channel admin
ignore channel admin|anarchy
````

### `then warn <message>`
Optional message to send to the player. Use | to define multiple messages, one of which will be selected randomly. Use the `{player}` variable to get the player and other variables normally.

### `then kick <reason>`
If specified, player will be kicked with the given message. Use the `{player}` variable to get the player and other variables normally.

### `then discord <channel> <message>`
Requires DiscordSRV. Send a message to the given Discord channel. Use the `{player}` variable to get the player and other variables normally.

### `then title <title|subtitle>`
Send a title with subtitle to the player, if possible. Use the `{player}` variable to get the player and other variables normally. Split the message with | to send the other part as subtitle.

Example:
````
then title &6Hi {player}|&cThis is a subtitle
````

### `then actionbar <message>`
Send action bar message to the player, if possible. Use the `{player}` variable to get the player and other variables normally.

### `then bossbar <color> <style> <seconds to show> <message>`
Send boss bar to the player, if possible. For message, use the `{player}` variable to get the player and other variables normally.

Use this link to select a color:
- https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/remain/CompBarColor.java

Use this link to select a style:
- https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/remain/CompBarStyle.java

### `then sound <name> <volume> <pitch>`
Plays a sound to the player. 

- Select the sound names from the following link:
https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/remain/CompSound.java

Example:
````
then sound ENTITY_ARROW_HIT_PLAYER 1.0 0.1
````

### `then notify <permission> <message or format>`
Send the given message to every other player on your network/server that has the given permission. Used for staff notifications.

You can also specify a format name there to be used.

Example:
````
then notify chatcontrol.rules.swear &8[&4{rule_name} violation&8] &c{player} wrote: {message}
then notify chatcontrol.rules.ad Ad_Info
````

### `then fine <amount>`
If specified, and you have Vault plugin installed, we will take the given amount of your currency from the player's bank account. Do not specify the currency symbol.

Example:
````
then fine 100
````

### `then points <warning set> <amount>`
If you have warning points enabled, we will give the amount of warning points to the given warning set of the player.

Example:
````
then points ads 50
````

### `then replace <replacement>`
Replace the matched part in the message with the given replacement. Use | to separate multiple replacements. Once will be randomly chosen from those.

Example:
````
then replace I am a fool!
then replace I am a fool!|I am an idiot!
````

### `then rewrite <replacement>`
See "then replace" above, except that we will replace the entire message with the replacement(s), not just the matched part of it. You can still use the | separator to specify multiple messages, one of which will randomly be selected.

### `then rewritein <world> <message>`
Same as "then rewrite" except that the message will only be rewritten in the specified world. You can still use the | separator to specify multiple messages, one of which will randomly be selected.

You can add multiple operators in the same rule for multiple worlds.

Example:
````
then rewritein hardcore This action is prohibited on the hardcore world.
````

### `then command <command1|command2>`
Commands that will be executed in the given order as the sender, with his permissions. Use | to define multiple commands, and use the `{player}` variable to get the player.

### `then console <command1|command2>`
Commands that will be executed in the given order from the console, with server privileges. Use | to define multiple commands, and use the `{player}` variable to get the player.

### `then bungeeconsole <server> <command1|command2>`
Commands that will be sent to BungeeCord to be executed. Use | to define multiple commands, and use the `{player}` variable to get the player.

The server variable can either be "bungee" (so we run the command on BungeeCord), or a name of another server where the command should be forwarded.

### `then abort`
Stop processing rules that follow after this one. We process rules from top to bottom of your files.

Example:
````
then abort
````

### `then deny`
Prevent the message from appearing in the chat by canceling it. If this is for books, signs, items etc. we will prevent their creation.

Example:
````
then deny
````

### `then deny silently`
Prevent the message from appearing for others but send it to sender, making him believe it was really sent out. Useful for blocking ads so that the player will not continue to spam them but will believe his advertisement has been seen (where in reality only admins have seen it and can take proper massive action).

Example:
````
then deny silently
````

### `dont verbose`
If you have Rules.Verbose enabled in settings.yml, the rule won't be shown in the console.

Example:
````
dont verbose
````

### `dont log`
If you have Log enabled in settings.yml, the rule won't be logged.

Example:
````
dont log
````

### `disabled`
This operator makes the rule disabled. It is used by the "/chatcontrol rule toggle" command.

Example:
````
disabled
````