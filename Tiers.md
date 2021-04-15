Writed ATM

```yaml
tiers:
  tier-3:
    display: "&f[&4Criminal&f]&r"
    minimum: -300000
    maximum: -150000
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &8is the baddest <TIER>."
      - "me another command"
      - "<@>me command from console"
    killed-commands:
      - "<@>jail <PLAYER> gta-jail 3600"
      - "<@>broadcast <PLAYER> &ahas been arrested !"
  tier-2:
    display: "&f[&cVillain&f]&r"
    minimum: -149999
    maximum:  -30000
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &cis really bad."
      - "me &cseriously guys."
    join-on-up-commands:
      - "me I'm not the most wanted anymore... Better !"
    join-on-down-commands:
      - "me I've made a big raberry today, ahah !"
    killed-commands:
      - "<@>jail <PLAYER> gta-jail 1800"
      - "<@>broadcast <PLAYER> &ahas been arrested !"
  tier-1:
    display: "&f[&eThug&f]&r"
    minimum:  -29999
    maximum:   -5000
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &eis not gentle."
    join-on-up-commands:
      - "me But I'm better than some guys !"
    join-on-down-commands:
      - "me But this wasn't me !"
  tier_0:
    display: "&f[&7Civilian&f]&r"
    minimum:   -4999
    maximum:    4999
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &7is the neutral neutral alignment."
      - "<@>me &6<PLAYER> &aHey ! Your karma is &6<KARMA> &r!"
    join-on-up-commands:
      - "me I'm not a thug anymore !"
    join-on-down-commands:
      - "me I've made some mistakes, back to normal."
  tier+1:
    display: "&f[&aVigilante&f]&r"
    minimum:    5000
    maximum:   29999
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &ais now a good guy who likes Streets of Rage games serie."
      - "me &ais a test, it will be sent by player."
      - "<@>me must not be sent by player but by console."
    join-on-up-commands:
      - "me I'm a good guy !"
    join-on-down-commands:
      - "me I just loss my sheriff star..."
  tier+2:
    display: "&f[&bSheriff&f]&r"
    minimum:   30000
    maximum:  149999
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &bhas right to kill anyone who mess him, yes."
    join-on-up-commands:
      - "me I AM THE LAW ! DROP YOU WEAPONS !"
    join-on-down-commands:
      - "me Heroes ? Nah."
  tier+3:
    display: "&f[&6Hero&f]&r"
    minimum:  150000
    maximum:  300000
    join-commands:
      - "<MESSAGE> &6<PLAYER>&r, you are now a <TIER> &r!"
      - "me &6is the hero !"
      - "me &6another command !"
      - "<@>me You can create an infinite amount of join-commands and tiers !"
```