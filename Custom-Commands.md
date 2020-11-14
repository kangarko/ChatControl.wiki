Commands like '/tag nick' are long and can be annoying. In the following example, I illustrate how you can allow the players to just type '/nick' instead.

You can put this code into rules/command.rs and learn more about how it works at [Rules](Rules).

````
match ^/(nick) (.*)
require perm nick.set.own &cInsufficient permission ({permission}).
then command tag nick $2
then deny
````

Using our rules you can literally create unlimited amount of aliases, simple and complex, the way you want it and how you need it. Check out our [Rules](Rules) section for how they work, and see the defaults in rules/ for tons of examples.

### On Using Commands.yml
Some people prefer Bukkit's way of creating command aliases. This is more limited but will work just fine, here's a tutorial on it: https://bukkit.gamepedia.com/Commands.yml