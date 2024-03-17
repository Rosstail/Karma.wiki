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
  send-message-on-karma-change: <boolean> # Sends message of karma changing while fighting
  send-message-on-tier-change: <boolean> # Sends message of tierchanging while fighting
  send-message-on-wanted-change: <boolean> # Sends message of wanted state while changing while fighting
  messages-delay: #seconds
    hit: <long>
    kill: <long>
  wanted:
    hit-duration: <String> #compatible with: [player_wanted_time] d h m s
    kill-duration: <String> #compatible with: [player_wanted_time] d h m s
    requirements:
      on-karma-gain: <boolean>
      on-karma-unchanged: <boolean>
      on-karma-loss: <boolean>
      refresh: true
    cancel-karma-change:
      wanted:
        on-karma-gain: <boolean>
        on-karma-loss: <boolean>
      innocent:
        on-karma-gain: <boolean>
        on-karma-loss: <boolean>
  commands:
    kill:
      command-list-name:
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

### Team systems

The team system allows to disable karma changes from fights depending of the "teams" of the two players.

It is actually only compatible with the vanilla team system from minecraft, but many systems (Faction, Towny, etc) could be added later or through API.

***

### Messages delay
The delays are made to avoid spamming a player too much. You can set the amount in seconds. If you don't want to have any message from PvP, do not put message for the mob in the config file AND/OR just set the corresponding lines in commentary in your lang file, at `fight.pvp`
***

### Wanted

The attacker of another player can be automatically set into a wanted state for an amount of time, time depending of if the attack just hurt or kills the victim. It is advised to use `[attacker_wanted_time]` then some values in days (Xd),  hours (Xh),  minutes (Xm) and seconds (Xh) in order to cumulate the wanted time. You can also use [now] but it is advised only for the kill.

The requirements to use the `hit/kill-duration` must be set for if the attacker wins karma, lose karma, or even without change. An innocent plyaer should have the right to fight back a wanted player or player with low karma (assuming low karma is evil).

Once a player is wanted, the `wanter.cancel-karma-change` section is useful to cancel karma changes from fights for the player. For example, you can forbid a player to reclaim karma from fights while wanted.

Plus, `wanted.requirements.refresh` will extend/refresh the wanted time of the player if he keeps fighting players.

***
### Commands

The `pvp.commands` section will perform commands upon fight between players. Actually only compatible upon killing, some features might be added later.

You can create as many section you want. The commands are compatible with the placeholders (just replace [player_karma] by [attacker_karma] or [victim_karma] for example).

You can also add requirements to execute the commands or not depending if the conditions are met. Every empty conditions are ignored. It is possible to check for the players karma, tier, or even wanted/innocent state.

In that case, you can make a list of command that will be executer only if an high-tier player kills another wanted player.

`pvp.commmands.kill.name.guarantee` (TRUE by default) will send the commands even if the karma change is cancelled (due to time period, worldguard flag...) if set to true. Else, the commands will only be executed if the karma change has occured. In all case, it can be used together with the other requirements.
***