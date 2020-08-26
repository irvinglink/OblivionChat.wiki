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

# Lang.yml

You can check _lang.yml_ [here](https://github.com/irvinglink/OblivionChat/blob/master/src/lang.yml). OblivionChat have their own placeholders, in a future it will have support for [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).