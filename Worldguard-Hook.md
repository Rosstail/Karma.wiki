If Worldguard 7+ is installed on your server, you will be able to use Worldguard regions to change how a region will handle fights using flags. It can works together with the Time fight system.

To enable Worldguard region fight system, set this line
```yaml
#config.yml
general:
  use-worldguard: true #works only for Worldguard 7+
```

Flags :
* karma-change-chance : (By default 100), the percentage of chance to see the karma of a player changed when he attack an entity or a player.
* karma-multiplicator : (By default 1), multiply the karma win/loss when attacker get his karma changed on fight.
* entry-min-karma: (Unset by default), Check if player has at least the required amount of karma set. If not, cancels the player movement.
* entry-max-karma: (Unset by default), Check if player karma does not overtake the flag. If the condition isn't respected, cancels the player movement.

This feature is perfect to create zones without karma change (a training arena as example), some creepy streets or a contrario a fully-secured place.