Unlike players, every entities have the same amount of karma and messages depending of their type. 
```yaml
#config.yml
entities:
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

HIT / KILL COMMANDS PLACEHOLDERS

> Used on killed-commands (commands or tier by tier commands)  
> You can use every placeholders [here](https://github.com/Rosstail/Karma/wiki/Language,-Placeholders-API-(PAPI)-custom-placeholders), but you must replace "player" by "attacker", examples:  
> `%karma_player_karma%` -> `%karma_attacker_karma%`.

***

CUSTOM ENTITIES NAME

In order to add a new entity in the list, you must write the entity name like this : `Zombie:` or `Zombie Villager:`, `Skeletton Horse:`, etc..:
You can use the names from [This website](https://minecraft.fandom.com/wiki/Mob#List_of_mobs) or you can use custom names, as long the mobs use this name, example:

```yaml
entities:
  content...:
  list:
    Zombie: #Any Zombie mob or mob named as "Zombie"
    Trevor: #Any mob renamed "Trevor"
    Iron Golem: #Affect any iron Golem or mob renamed
```
