Fighting mobs can grant or remove karma, triggers commands and send messages to player.

```yaml
#config.yml

pve:pve:
  send-message-on-karma-change: <boolean>
  messages-delay:
    hit: <int>
    kill: <int>
  list:
    <EntityName>:
      hit-karma-reward: <double>
      hit-message: <String>
      kill-karma-reward: <double>
      kill-message: <String>
      hit-commands:
        - <String>
        - etc...
      kill-commands:
        - <String>
        - etc...
    etc...
```
***

### Mobs name

In order to add a new entity in the list, you must write the entity name like this : `Zombie:` or `Zombie Villager:`, `Skeletton Horse:`, etc..:
You can use the names from [This website](https://minecraft.fandom.com/wiki/Mob#List_of_mobs) or you can use custom names, as long the mobs use this name, example:

```yaml
pve:
  list:
    Zombie: #Any Zombie mob or mob named as "Zombie"
    Iron Golem: #Affect any iron Golem or mob renamed
    Trevor: #Any mob renamed "Trevor"
```

### Messages delay
The delays are made to avoid spamming a player too much. You can set the amount in seconds. If you don't want to have any message from PvE, do not put message for the mob in the config file AND/OR just set the corresponding lines in commentary in your lang file, at `fight.pve`

> Used on `hit-commands` and `killed-commands` (commands or tier by tier commands)  
> You can use every placeholders [here](https://github.com/Rosstail/Karma/wiki/Language,-Placeholders-API-(PAPI)-custom-placeholders), but you must replace "player" by "attacker", examples:  
> `[player_karma]` -> `[attacker_karma]`.

## Mythicmobs and other plugins
There is no compatibilty with these plugins but since the 1.14.0, it is seriously planned to add this possibility.
