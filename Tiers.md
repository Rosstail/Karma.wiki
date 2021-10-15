While karma is just a numerical value, it is mostly used for the Tier system. You can make it as Wanted Level in GTA, Light vs Dark sides of the Force, alignement (Good, Neutral, Evil) like in DnD. Each tier can have some comportment.

```yaml
#config.yml
tiers:
  no-tier-display: <String>
  no-tier-short-display: <String>
  list:
    tier-1: #identifier
      display: <String>
      short-display: <String>
      minimum: <double>
      maximum: <double>
      score:
        tier-1: <double>
        other-tier: <double>
        none: <double> #If the victim does not have a tier
        etc...
      join-commands:
        - <String>
        - <String>
        etc...
      join-on-up-commands: #useless if it is the tier with the lower karma amounts
        - <String>
        etc...
      join-on-down-commands: #useless if it is the tier with the higher karma amounts
        - <String>
        etc...
      killed-commands:
        commands:
          - <String>
        other-tier-1: #replace with another tier identifier
          - <String>
        other-tier-2: #replace with another tier identifier, etc
          - <String>
        etc...
    etc...
```

***
HOW DOES IT WORK ?

Note that the tiers are read and listed following the order in config.

`minimum` and `maximum` are values to reach and stay in the specific tier.

`score` Is useful on hit/kill karma calculations, if you want a static amount depending of what tier is the attacker and the victim.

Everytime the player get his karma changed, the plugin will check if the new karma amount will stay in his tier or change to another one.
When the player changes karma, some commands can be thrown depending or not of how he managed to reach the tier:
* `join-commands` : No matter how the player joined this tier, the commands here will be launched.
* `join-on-up-commands` : launch commands if the previous tier was listed before the new one.
* `join-on-down-commands` : launch commands if the previous tier was listed after the new one.
* `killed-commands` : For everything inside, please check the COMMANDS PLACEHOLDER section below.
* > `commands` : launch commands when the victim is killed by a player.
* > `tier-identifier` : launch commands if the attacker is in this tier. You can add every tiers you want

***
JOIN COMMANDS PLACEHOLDERS

> Used on join-commands, join-on-up-commands, join-on-down-commands
> Commands are sent by the console.

* `%player% (At the beginning of line): The command will be sent by the player instead of the console. Else, it will be replaced by the player name
* `%karma_player_karma%` : will be replaced by the player karma
* `%karma_player_previous_karma%` : will be replaced by the previous player karma
* `%karma_player_tier%` : Display the player tier identifier.
* `%karma_player_tier_display%` : Display the player tier display.
* `%karma_player_tier_short_display%` : Display the player tier display.
* `%karma_player_previous_tier%` : Display the player previous tier identifier.
* `%karma_player_previous_tier_display%` : Display the previous player tier display.
* `%karma_player_previous_tier_short_display%` : Display the player tier display.
* `%karma_player_diff_karma%` : Display the difference between the actual and the previous karma amount

KILLED COMMANDS PLACEHOLDERS

> Used on killed-commands (commands or tier by tier commands)
> You can use every placeholders on JOIN COMMANDS PLACEHOLDERS list, but you must replace "player" by "attacker" or "victim", examples:
> `%karma_player_karma%` -> `%karma_victim_karma%`, `%karma_attacker_karma%`.

* `%message%` : Placed at the beginning of the line, it will send a message to the victim. You can use this right behind an %attacker% or a %victim% to send the message to this player.
