# Vanilla Commands Overwriting Plugin Commands

In Minecraft servers, vanilla commands can sometimes override plugin commands when they share the same name (e.g. /tell).
<br>
To resolve this, you can:

* Use the plugin's namespace (e.g. ``/PluginName:Command``).
* Override vanilla commands in commands.yml or with command management plugins.
* Adjust plugin configurations to rename or prioritise commands.

This ensures the desired version of the command is used.
<br> 

*** 

# Guide On How To Resolve Command Conflicts!
### In this guide I will be demonstrating how to do this if the vanilla ``/msg`` command is overriding ChatControl's ``/msg`` command.
### Not what you need help with?? Check out [common-issues with commands](https://github.com/kangarko/ChatControl-Red/wiki/Common-Issues#commands)
<br><br>
## Step 1. 
Open the ``commands.yml`` file in the root/server directory. This is where you will make your custom command.
<br><br><br>
## Step 2.
Once you have opened the file add the command under ``aliases``, then place the actual command below.
<br>
<br>

Typically the "actual" command uses this syntax ``/PluginName:Command`` but as ChatControl allows users to fully customise each command, we must use the first alias we find in our settings, instead of the plugin-name.
<br><br>

**See below for an example of ChatControl settings for Private Messages**

```yml
  # The tell command aliases.
  # EDIT AS YOU WISH BUT THERE MUST BE AT LEAST ONE ALIAS
  Tell_Aliases: [tell, w, m, t, pm, message, msg, whisper]
```
In this example, as “tell” is the first aliase, my commands will follow this syntax.
<br>
```
/tell:tell
/tell:w
/tell:m
/tell:t
/tell:pm
/tell:message
/tell:msg
/tell:whisper
```
These are the “actual” commands we will use, to ensure the correct commands are executed when using `/tell` etc.
<br>
<br>

**See below for `commands.yml` setup for all the commands listed in my setting**.
```yml
aliases:
  tell:
  - tell:tell $1-
  w:
  - tell:w $1-
  m:
  - tell:m $1-
  t:
  - tell:t $1-
  pm:
  - tell:pm $1-
  message:
  - tell:message $1-
  msg:
  - tell:msg $1-
  whisper:
  - tell:whisper $1-
```
<br><br>
## Step 3.
Restart the server to make these changes go into full effect.
