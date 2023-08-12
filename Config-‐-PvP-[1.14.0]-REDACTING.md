This section is made to handle karma changes and other comportments when players fights each other.

```yaml
#config.yml

pvp:
  # You can make your own expression, any error will lead to a result of 0.
  hit-attacker-change-expression: <String>
  kill-attacker-change-expression: <String>
  hit-victim-change-expression: <String> #does not trigger wanted
  kill-victim-change-expression: <String> #does not trigger wanted
  team-system-cancel:
    scoreboard-team: #Default scoreboard team in minecraft
      enable: <boolean>
      same-team: <boolean> #cancel if players in the same scoreboard team
      other-team: <boolean>
  messages-delay: #seconds
    hit: <long>
    kill: <long>
  wanted:
    hit-duration: <String> #compatible with: [player_wanted_time] d h m s
    kill-duration: <String> #compatible with: [player_wanted_time] d h m s
    requirements:
      on-karma-gain: false
      on-karma-unchanged: false
      on-karma-loss: true
      refresh: true
    cancel-karma-change:
      wanted:
        on-karma-gain: true
        on-karma-loss: false
      innocent:
        on-karma-gain: false
        on-karma-loss: true
  commands:
    kill-commands:
      command-name:
        requirements: # any requirement is ignored if empty
          guarantee: <boolean> # default true. If true, commands are sent before checking time periods and worldguard regions. Else, triggers if time periods and worldguard region check are good.
          attacker-tier :
            - "tierName" #first lines with "!tierName" to use all tiers BUT.
          victim-tier:
            - "etc"
          attacker-status: <String> #WANTED / INNOCENT
          victim-status: <String> #WANTED / INNOCENT
          attacker-minimum-karma: <float>
          attacker-maximum-karma: <float>
        commands:
          - <String>
          -  "etc..."
      etc...:
```
***

### Change expressions

The karma change expressions will change the karma of the attacker and the victim when hit or killed. The damage for a hit must be at least to 1.0. kill changes and hit changes does not cumulate.

The calculation can use placeholders, parenthesis, mathematical signs etc... but any error will lead to a result of 0.0 karma change. Empty expressions are ignored.

Also, the attacker karma changes can trigger some things inside the `pvp.wanted` feature while victim karma changes will not.

***

## Team systems 
# REDACTING BOOKMARK

***

### Messages delay
The delays are made to avoid spamming a player too much. You can set the amount in seconds. If you don't want to have any message from PvP, do not put message for the mob in the config file AND/OR just set the corresponding lines in commentary in your lang file, at `fight.pvp`
***

## Wanted

***
## Kill commands

***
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