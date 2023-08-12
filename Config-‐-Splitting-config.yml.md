If the config.yml file is too big for your preferences, you can split the main parts in other files. Example:

```
# config.yml

locale: "./subconfigs/locale.yml" #

karma: #Stills in config.yml
  default: 0
  minimum: -30000
  maximum:  15000

pvp: "./anotherfolder/fights.yml"
pve: "./anotherfolder/fights.yml" # same as pvp
```

Lets check the locale config:
```
# plugins/karma/subconfigs/locale.yml

locale:
  lang: "en_EN"
  decimal-display: 2 #The number of digits behind Karma amounts on display (does not affect storage or calculations)
  title: #Duration of the title in ticks (20ticks = 1 second)
    fade-in: 1
    stay: 20
    fade-out: 1
```

***