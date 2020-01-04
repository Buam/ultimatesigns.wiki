## Colored signs
To use colors on signs, simply put color codes in front of your text:

```
&fThis text is white
&4This text is red
```

## Per-User signs
You can use variables on signs which get updated for every player. That means that every sign has a different text for every player. This can be used to display a players name, level and much more!

To use variables on signs simply put your variable in brackets [] for example:

```
&6Hey, [player]!
&cPlayers online: [online]
```

### Using Placeholders
To use placeholders on signs, simply put the Placeholder on the sign like this:
```
&1Hey,
&6%player_name%
```
This feature requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).
### Variables
These are all the variables that are available to you:

| Variable      | Function                                                  |
|---------------|-----------------------------------------------------------|
| [balance]     | The player's balance. Requires Vault                      |
| [displayname] | The player's displayname including Prefix and Suffix      |
| [player]        | The player's name                                         |
| [uuid]        | The unique identifier of a player                         |
| [world]       | The name of the world a player is in                      |
| [level]       | The experience level of a player                          |
| [online]      | How many players are online on the server                 |
| [lastused]    | The time in seconds since the player has last used a sign |
| [uses]        | How many times the player has used this sign              |