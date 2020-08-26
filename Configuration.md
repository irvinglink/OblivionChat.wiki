# Channels.yml

This file is used for create the channels.

```yml
Channels:
  Global:
    default: true
    console_log: true
    permission: OblivionChat.channel.global
    range: 20
    max_players: -1
    format: "&7&l[&6&lGlobal&7&l] &a%oblivion_player_displayname% &f%oblivion_player_message%"
  Test:
    default: false
    console_log: true
    permission: OblivionChat.channel.global
    range: 100
    max_players: -1
    format: "&7&l[&a&lTest&7&l] &a%oblivion_player_displayname% &b%oblivion_player_message%"
```

| Key | Type | Description |
| ------------- | ------------- | ------------- |
| default | Boolean | Set the default Channel. **Do not set default for more than one channel** |
| console_log | Boolean | It will display the messages in console. |
| permission| String | Players can only join the channel if they have the permission. |
| range | Integer | Range that players need to be to receive the message. |
| max_players | Integer | If the value is -1 it will not have limit for the quantity of players in channel. |
| format | String | Format for the chat you can use [placeholders](https://github.com/irvinglink/OblivionChat/wiki/Placeholders). |

# Lang.yml

You can check _lang.yml_ [here](https://github.com/irvinglink/OblivionChat/blob/master/src/lang.yml). OblivionChat have their own placeholders, in a future it will have support for [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).