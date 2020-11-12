ChatControl enables you to take full control on how any chat message looks like. You an create unlimited amount of different chat styles and use them in all places of the plugin, not just while chatting.

You can use formats to send interactive messages with hover and click elements, such as creating an entire help system that will show a book to player when he clicks a part of a format!

### A Tip On Placeholders
We support PlaceholderAPI with the {player_name} syntax, a predefined set of our placeholders and custom JavaScript placeholders. See [Variables](Variables).

## Introduction to Formats
The Formats section consists of two important elements.

### **1) Format names**
### **2) Format parts**


## Creating Our First Format

## Conditional Format

Some people prefer to use ChatControl instead of any prefix-management or permission plugin to print different chat messages for different ranks. Here's an example. Please also see the Parts Option section below for an explanation on the different keys.

To use this, place this in the Formats section in your formatting.yml and then refer to it from elsewhere by calling Ranked_Format name, such as in _Formatting.Default_ key above in the same file.

````yaml
  # This format is called "Ranked_Format" and will show different
  # parts before the player's prefix and name depending on what
  # permission the player (the sender) has.
  Ranked_Format:
    Rank_1:
      Message: "&c[Admin] "
      Sender_Permission: "my.rank.admin"
    Rank_2: 
      Message: "&9[Mod] "
      Sender_Permission: "my.rank.mod"
    Rank_3: 
      Message: "&6[Helper] "
      Sender_Permission: "my.rank.helper"
    The_Rest: 
      Message: "&7{pl_prefix+}{player}&7: &f{message}"
 ````
 
## Part Options
You can write multiple options to each part enhance its functionality up to your requirements. Simply write the setting key and a value from the list below and effect will take place upon when you reload the plugin (/chc reload).
