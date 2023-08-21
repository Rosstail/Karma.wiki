This feature grants the possibility to change karma of a player upon breaking or destroying blocks.

```yaml
blocks:
  list:
    # https://minecraft-ids.grahamedgecombe.com/
    # Be careful to use the blocks name, not the item (carrot for item, CARROTS for block)
    section1: #CAN BE BLOCK NAME
      regex: <String> #optional. *_LOG for anything before _LOG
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

It is possible to create reward or punishment to the karma for the player who place or break a block. Any empty data/condition section will be ignored.

The name of the section (`section1` for this example) can be a block name or just an identifier. `BIRCH_LOG` will use this section upon breaking or placing a log of birch. Examples of block names [this website](https://minecraft-ids.grahamedgecombe.com/).

The `regex` value is optional if your section name is already a block name. It is able to handle regex. You can add one or multiple wildcards `*` inside the regex to select any characters. You can learn more about regex [on this website](https://regexone.com/).
* `*FENCE*` is compatible with every FENCES and FENCES GATE, no matter the material (birch, crimson...).
* `(RED|YELLOW)_WOOL` is compatible with only RED WOOL and YELLOW WOOL
* `*` will work on ANY BLOCK.

Each section is separated between `place` and `break` section.
  * Inside, `value` is the karma you give to the player upon action. can be negative.
  * `reset-overtime` will reset all the current overtime countdown from the overtime feature  if true.

***

### Block datas

The block datas works as requirements in order to change karma or reset overtime. Actually, only the `age` works.

The `age` is useful to give karma upon placing crops and breaking cultures with specific ranges of age (generally between 0 and 7). You can revert the selection by setting the `blacklist` to true.