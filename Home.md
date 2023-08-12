Welcome to the Karma wiki!

Karma is a Minecraft Spigot plugin designed to create your own reputation system with customisation, and dynamic features.

I am always okay with adding new default language files. feel free to propose Pull requests or directly into my discord server.

**[DISCORD SERVER FOR SUPPORT](https://discord.gg/5g4fWeHAJD)**

***

### **Contents**
* [Commands and permissions](https://github.com/Rosstail/Karma/wiki/Commands-and-permissions)
* [Language system and placeholders](https://github.com/Rosstail/Karma/wiki/Language-system-and-placeholders)
* [Karma](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Karma)
* [Tiers](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Tiers)
* [Wanted system](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Wanted-system)
* [PvP](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-PvP)
* [Time periods](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Time-periods)
* [Worldguard flags](https://github.com/Rosstail/Karma/wiki/Worldguard-flags)
* [PvE](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-PvE)
* [Overtime schedule](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Overtime-schedule)
* [Blocks placing and breaking](https://github.com/Rosstail/Karma/wiki/Config-%E2%80%90-Blocks-placing-and-breaking)

***

### Managing config.yml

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

**Paused features**
* [API](https://github.com/Rosstail/Karma/wiki/API)
* [Player vs Citizens](https://github.com/Rosstail/Karma/wiki/PvCitizens)