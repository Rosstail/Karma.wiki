While karma is just a numerical value, it is mostly used for the Tier system. You can make it as Wanted Level in GTA, Light vs Dark sides of the Force, alignement (Good, Neutral, Evil) like in DnD. Each tier can have some comportment.

```yaml
#config.yml
tiers:
  tier-1: #identifier
    display: <String>
    minimum: <double>
    maximum: <double>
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
      - <String>
      etc...
  etc...
```

***
HOW DOES IT WORK ?

Note that the tiers are read and listed following the order in config.

`minimum` and `maximum` are values to reach and stay in the specific tier.

Everytime the player get his karma changed, the plugin will check if the new karma amount will stay in his tier or change to another one.
When the player changes karma, some commands can be thrown depending or not of how he managed to reach the tier:
* `join-commands` : No matter how the player joined this tier, the commands here will be launched.
* `join-on-up-commands` : launch commands if the previous tier was listed before the new one.
* `join-on-down-commands` : launch commands if the previous tier was listed after the new one.

On specific tiers, if the player is killed by another one, the commands listed in `killed-commands` will trigger.

***
COMMANDS PLACEHOLDERS

* `<@>` placed at the beginning of the line will send command from console instead of from player
* `<PLAYER>` will be replaced by the player name
* `<KARMA>` will be replaced by the player karma
* `<TIER>` will be replaced by the player's tier.