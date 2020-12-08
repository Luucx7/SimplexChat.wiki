# Channels configuration #

A channel is a different chat players can type in. You can set the properties in the channels.yml file.

## Default channel settings

### format:
The format is what will be displayed in chat when a player types in this channel.
The player name will be replaced on <player>, and the message on <message>. It does support everything, MineDown, Placeholders and etc
To query the player tag, you can use a placeholder e.g. %luckperms_prefix% (it does need /papi ecloud download LuckPerms and /papi reload)

**example:** '&e[l] %luckperms_prefix% &e<player>&9&l> &e%luckperms_suffix%%chat_color%<message>'

### command:
This is where you will define the channel command, used to type in it.
Needs to be a string.

**example:** 'l'

### broadcast:
It defines if the message should be sent across all players (or all players with permission) and ignore the distance beetween the player and the sender.

**values:** true or false

### radius:
If broadcast is set to false, this is the distance a player needs to be of the sender to receive the message.
The value is set in blocks.

**example:** 200

### restrict:
If the players needs an specific permission to see and send messages in this chat.

**values:** true or false

### permission:
If restrict is true, this is the permission players need to use this chat.

**example:** chat.admin

### actionbar:
Enables or disables an actionbar message sent to the sender, with the amount of players who read the chat message.

**values:** true or false

## Local channel settings:

**enable:**
On the local channel setting, you can enable or disable it.
If disabled, the plugin will NOT handle the vanilla minecraft chat, it will NOT be disabled.
This is useful if you only need extra channels and have some plugin that already handles chat (e.g. minigames)

**values:** true or false