## Upgrading ChatControl 10.
Unlike most plugins, we have fully automatic upgrade between each version of the same generation. That means you can update from version 10.0.0 to version 10.2.5 by just dragging and dropping the new JAR file to your plugins/ folder. Make sure to remove the old one, though. There may be edge cases, so please read the changelogs.

ChatControl will print messages regarding what we changed in your files. Major files such as settings.yml will retain comments even after updating, but anything you put into # comments will be lost. If there's an unused key, we will move it to settings_unused.yml.

![In version update](https://i.imgur.com/v5uydb8.png)

## Upgrading from ChatControl Pro (8.X.X).


## Upgrading from ChatControl Free (5.X.X).
Unfortunately, due to the amount of changes, you will need to regenerate your folders. If you spent months creating your rules, don't worry. Almost all of the syntax will work the same, but we still encourage a clean install due to minor changes you will face. Please see [Rules](Rules) and check your operators.