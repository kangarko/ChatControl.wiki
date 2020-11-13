Formats are a way of styling your chat.

ChatControl enables you to take full control on how any chat message looks like. You an create unlimited amount of different chat styles and use them in all places of the plugin, not just while chatting.

You can use formats to send interactive messages with hover and click elements, such as creating an entire help system that will show a book to player when he clicks a part of a format!

#### Placeholders

We support PlaceholderAPI and thousands of variables you can use in your chat messages.

You can also allow players to use certain placeholders in chat, such as "[item]". 

_TODO IMG HERE_

See [Variables](Variables).

## Formats And Parts
Each format has its own file in the formats/ folder.

Each format itself can have unlimited amount of parts. Each part has different settings, such as hover setting, so you can hover your mouse and get different information from each part of the message.

### Creating Our First Format
 
## Part Options
You can write multiple options to each part enhance its functionality up to your requirements. Simply write the setting key and a value from the list below and effect will take place upon when you reload the plugin (/chc reload).

### TIP: Making Player Prefixes

Some people prefer to use ChatControl instead of any prefix-management or permission plugin for different ranks. 

Here's an example that works fine. To use this, place these parts in your format where you want to use it. Please study the sections above on how to use this.

````yaml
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