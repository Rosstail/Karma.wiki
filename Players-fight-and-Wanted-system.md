This section is made to handle karma changes and other comportments when players fights each other.

```yaml
#config.yml
pvp:
  hit-reward-expression: <String>
  kill-reward-expression: <String>
  messages-delay:
    hit: <int>
    kill: <int>
  wanted:
    enable: <boolean>
    countdown-on-disconnect: <boolean>
    duration: <String>
    max-duration: <String>
    conditions:
      on-karma-gain: <boolean>
      on-karma-unchanged: <boolean>
      on-karma-loss: <boolean>
      refresh: <boolean>
    cancel-karma-change:
      wanted:
        on-karma-gain: <boolean>
        on-karma-loss: <boolean>
      innocent:
        on-karma-gain: <boolean>
        on-karma-loss: <boolean>
    commands:
      enter:
        - <String>
        - <String>...
      refresh:
        - <String>
        - <String>...
      exit:
        - <String>
        - <String>...
      punish:
        - <String>
        - <String>...
```

`hit-reward-expression` and `kill-reward-expression` are mathematical expressions that can use local placeholders to changes the attacker/killer karma dinamically.
You can also use the placeholder `%karma_attacker_victim_tier_score%`, that be replaced by the value specified in `tiers.list.[attacker tier].score.[victim tier]` In the config.yml


* `pvp.messages-delay.hit/kill` are the delay between messages on pvp fights to avoid spam.
* `wanted` is a feature to punish player that attack another unlegitimaley and avoid bad karma changes for player that defend themselves.
* `wanted.countdown-on-disconnect` if enabled, a disconnected player will see his wanted time reduced over time. Else, the timer will be the same event after a huge period of disconnexion.
* `wanted.duration` The time a player will stay in Wanted.
* `wanted.max-duration` The maximum time of wanted a player can cumulate. be careful if you use player wanted time here, else the amount can be unreachable.
For both `wanted.duration and wanted.max-duration`:
1. Compatible with `%karma_player_wanted_time%`, `%timestamp%` and `%now%`. You can use xd Xh xm xs xms to add respectively days, hours, minutes, seconds and milliseconds if needed.
2. `%karma_player_wanted_time%`, will be the highest value between timestamp and the player wanted-time.
3. Use `%now%` or `%timestamp%` if you want to get the current time.
* `wanted.conditions.on-karma-gain/unchanged/loss` will active or refresh the delay depending of the karma changes of player in a pvp fight
* `wanted.conditions.refresh` If true, the wanted time will refresh if the player keep fighting players.
* `wanted.cancel-karma-change` Cancels or not the karma changes from an attacker who attacks another if the karma increase or decrease.
* `wanted.commands` Throws commands when a player enter, refresh (connect while wanted, keep doing reprehensible actions) or leave Wanted state. These commands use %player% placeholder exept for `wanted.commands.punish`
* `wanted.commands.punish` commands are triggered if an innocent player with a tier that provides punish kills a wanted player. These commands can use %attacker% and %victim%.