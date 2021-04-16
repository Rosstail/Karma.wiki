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

In order to add a new entity in the list, you must write the entity name like this : `"Zombie"` or `"ZombieVillager"`, `"SkelettonHorse"`, etc..
