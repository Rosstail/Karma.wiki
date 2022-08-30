Unlike players, every entities have the same amount of karma and messages depending of their type. 
```yaml
#config.yml
entities:
  <EntityName>:
    hit-karma-reward: <double>
    hit-message: <String>
    kill-karma-reward: <double>
    kill-message: <String>
  etc...
```

In order to add a new entity in the list, you must write the entity name like this : `Zombie:` or `Zombie Villager:`, `Skeletton Horse:`, etc..:
You can use the names from [This website](https://minecraft.fandom.com/wiki/Mob#List_of_mobs) or you can use custom names, as long the mobs use this name, example:

```yaml
entities:
  messages-delay:
    hit: <int>
    kill: <int>
  list:
    Zombie: #Any Zombie mob or mob named as "Zombie"
    Trevor: #Any mob renamed "Trevor"
    Iron Golem: #Affect any iron Golem or mob renamed
```

The delays between message is shared between hit and kill messages.