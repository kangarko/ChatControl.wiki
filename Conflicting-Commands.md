# Vanilla Commands Overwriting ChatControl's Commands

In Minecraft servers, vanilla commands can sometimes override plugin commands when they share the same name (e.g. /tell).
<br>
To resolve this, you can:

* Override vanilla commands in ``commands.yml`` or with command management plugins.
* Adjust plugin configurations to rename or prioritise commands.
* Use the command namespacing (e.g. ``/PluginName:Command``)
> Typically it follows this syntax, however, due to how ChatControl registers commands this syntax is slightly different.<br>
> For ChatControl, the syntax is as follows ``/FirstCommandAlias:Command``<br><br>
> **For Example, this is my settings for Private Messages**
> ```yml
>  # The tell command aliases.
>  # EDIT AS YOU WISH BUT THERE MUST BE AT LEAST ONE ALIAS
>  Tell_Aliases: [tell, w, m, t, pm, message, msg, whisper]
>```
> Which means the ``command namespacing`` will follow this syntax ``/tell:tell``, ``/tell:w``, ``/tell:m`` etc

**This ensures the desired version of the command is used.**
<br><br> 

*** 

# Guide On How To Resolve Command Conflicts!
This guide will show you how to override vanilla commands in ``commands.yml``<br>
If this is not what you need help with, check out [common-issues with commands](https://github.com/kangarko/ChatControl-Red/wiki/Common-Issues#commands)!
<br><br><br>
## Step 1. Find The Commands Namespacing.
Open ``/plugins/ChatControlRed/settings.yml``, this will help you work out the ``command namespacing`` syntax for the conflicting commands, which is needed in **STEP 3**.<br><br>
**Example for ``Private_Messages`` and its command aliases**
```yml
  # The tell command aliases.
  # EDIT AS YOU WISH BUT THERE MUST BE AT LEAST ONE ALIAS
  Tell_Aliases: [tell, w, m, t, pm, message, msg, whisper]
```
Based on these settings, the ``command namespacing`` will follow this syntax:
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
<br><br>
## Step 2. Open ``commands.yml`` File
Open the ``commands.yml`` file in the root/server directory. This is the same location where the ``server.jar`` & ``server.properties`` files and the "plugins" folder are located.<br><br>
This is where you will override these commands to ensure the correct commands are used.
<br><br><br>
## Step 3. Make Changes To ``commands.yml``
Once you have opened the file add the "command alias" under ``aliases``, then below that, place the commands using ``command namespacing``. These are the commands you got in **STEP 1**.<br><br>
**Example of ``commands.yml`` setup based on the ``Private_Messages.Tell_Aliases`` settings in ChatControl.**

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
## Step 4. Restart The Server
Restart the server to make these changes go into full effect.