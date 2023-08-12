If the config.yml file is too big for your preferences, you can split the main parts in other files. Example:

```yaml
# config.yml

locale: "./subconfigs/locale" #

karma: #Stills in config.yml
  default: 0
  minimum: -30000
  maximum:  15000

pvp: "./anotherfolder/fights"
pve: "./anotherfolder/fights" # same as pvp
```

Lets check the locale config:
```yaml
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