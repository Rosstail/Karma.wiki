This section is made to handle karma changes and other comportments when players fights each other.

```yaml
#config.yml
pvp:
  # You can make your own expression
  hit-reward-expression: <String> #(-1 * (%karma_victim_karma% + 3000) / 50)
  kill-reward-expression: <String> #(-1 * (%karma_victim_karma% + 3000) / 10)
  crime-time: #if a player attacks another one, everybody can attack him back without karma changes (unless if the defender is an agressor)
    enable: <boolean>
    delay: <long> #delay in second that a player is an agressor.
    # Enable or not the karma change if the defender won/less some karma or stay at the same karma.
    # Useful for avoid messages in a future update too.
    active-on-up: <boolean>
    active-on-still: <boolean>
    active-on-down: <boolean>
    refresh: <boolean>
  hit-message-on-karma-increase: <String>
  kill-message-on-karma-increase: <String>
  hit-message-on-karma-decrease: <String>
  kill-message-on-karma-decrease: <String>
```

`hit-reward-expression` and `kill-reward-expression` are mathematical expressions that can use local placeholders to changes the attacker/killer karma dinamically.
You can also use the placeholder `%karma_attacker_victim_tier_score%`, that be replaced by the value specified in `tiers.list.[attacker tier].score.[victim tier]` In the config.yml

`crime-time` is a feature to punish player that attack another unlegitimaley and avoid bad karma changes for player that defend themselves.  
`crime-time.delay` The amount of time in seconds an aggressor is marked. This will refresh if he keep attacking (and even defending) during this period  
`crime-time.active-on-up/still/down` will active / refresh the delay if the player win, keep or lose karma respectfully  
`crime-time.refresh` If true, the crime-time will refresh if an agressor keeps hitting/killing players  