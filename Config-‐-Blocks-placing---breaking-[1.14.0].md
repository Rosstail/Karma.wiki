This feature grants the possibility to change karma of a player upon breaking or destroying blocks.

```yaml
blocks:
  list:
    # https://minecraft-ids.grahamedgecombe.com/
    # Be careful to use the blocks name, not the item (carrot for item, CARROTS for block)
    ITEM_TYPE:
      break:
        data: #optional
          age: #useful on crops
            blacklist: <boolean>
            ages:
              - <int>
        value: <float>
        reset-overtime: <boolean>
      place:
        etc...
```

### Explanations

It is possible to create reward or punishment to the karma for the player who place or break a block. Any empty section will be ignored.

Each block is separated between `place` and `break` section.
  * Inside, `value` is the karma you give to the player upon action. can be negative.
  * `reset-overtime` will reset all the current overtime countdown from the overtime feature  if true.
 
The block name must be like [this website](https://minecraft-ids.grahamedgecombe.com/).

***

### Block datas

The block datas works as requirements in order to change karma or reset overtime. A tually, only the `age` works.

The `age` is useful to give karma upon placing crops and breaking cultures with specific ranges of age (generally between 0 and 7). You can revert the selection by setting the `blacklist` to true.