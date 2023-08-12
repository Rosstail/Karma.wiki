### Select lang file

```yaml
#config.yml
general:
  lang: <String>
```

Edit `general.lang` with the language you want: if your file in lang/ is named `en_EN.yml`, put `en_EN` inside.

### Create or edit a lang file

You can add any language file inside the lang folder if Karma does not generate it by default. (You can even suggest me your lang file on Isues, pull request or discord)  

Heres the structure of a lang file:

```yaml
prefix: "&f[&aKarma&f]&r "

format:
  datetime:
  datetime-never:
  countdown:  #use dd, d, hh, h, mm, m, ss, s between brackets {}

commands:
  by-player-only:
  permission-denied:
  insert-player-name:
  wrong-command:
  wrong-value:
  player-does-not-exist:
  player-no-data:
  help:
    header:
    line:
  check:
    desc:
    self:
      desc:
      result:
    other:
      desc:
      result:
  edit:
    desc:
    player:
      desc: <String>
      disconnected-player: <String>
      player-no-data: <String>
      out-of-bounds: <String>
      karma:
        desc: <String>
        set:
          desc: <String>
          result: <String>
        add:
          desc: <String>
          result: <String>
        remove:
          desc: <String>
          result: <String>
        reset:
          desc: <String>
          result: <String>
      tier:
        desc: <String>
        set:
          desc: <String>
          result: <String>
      wanted:
        desc: <String>
        set:
          desc: <String>
          result: <String>
        add:
          desc: <String>
          result: <String>
        remove:
          desc: <String>
          result: <String>
        reset:
          desc: <String>
          result: <String>
  shop:
    header: <String>
    line: <String>
    not-exist: <String>
    buy:
      desc: <String>
      success: <String>
      failure: <String>
  reload:
    desc: <String>
    result: <String>
  save:
    desc: <String>
    result: <String>
  eval:
    desc: <String>
    result: <String>

storage:
  type: <String>

player:
  online: <String>
  offline: <String>

karma:
  on-change: <String>

tier:
  on-change: <String>
  none:
    display: <String>
    short-display: <String>

fight: #ALL OPTIONAL HERE
  pvp:
    hit:
      on-karma-gain: <String>
      on-karma-unchanged: <String>
      on-karma-loss: <String>
    kill:
      on-karma-gain: <String>
      on-karma-unchanged: <String>
      on-karma-loss: <String>
  pve:
    hit:
      on-karma-gain: <String>
      on-karma-unchanged: <String>
      on-karma-loss: <String>
    kill:
      on-karma-gain: <String>
      on-karma-unchanged: <String>
      on-karma-loss: <String>

wanted:
  status:
    innocent:
      display: <String>
      short: <String>
    wanted:
      display: <String>
      short: <String>
  event:
    on-enter: <String>
    on-refresh: <String>
    on-exit: <String>
```

### Colours

You can use both types of colours in the plugin, Minecraft color codes and Hex colours:
* [Minecraft Color codes](https://www.digminecraft.com/lists/color_list_pc.php) Put the code before (or inside) the text you want
* Hex colors (1.16+): put `{#RRGGBB}` before or inside the text that you want. [Help for HEX colors](https://marketing.istockphoto.com/blog/hex-colors-guide/)

Karma provides some custom placeholders that you can use both in karma itself or on any other plugin if you have PlaceHolderAPI on the server.

### PLACEHOLDERS

DO NOT ADD KARMA TO PAPI ECLOUD, ELSE YOU'LL HAVE SOME CONFLICTS

* `%karma_player_karma%` : Replaced by the player amount of karma
* `%karma_player_tier%` : Replaced by the tier identifier of the player
* `%karma_player_tier_display%` : Replaced by the tier display of the player
* `%karma_player_tier_short_display%` : Replaced by the shortened tier display of the player
* `%karma_player_tier_minimum%` : Replaced by the minimum amount of karma to join this tier
* `%karma_player_tier_maximum%` : Replaced by the maximum amount of karma to join this tier
* `%karma_player_previous_karma%` : Replaced by the previous player amount of karma
* `%karma_player_previous_tier%` : Replaced by the previous tier identifier of the player
* `%karma_player_previous_tier_minimum%` : Replaced by the minimum amount of karma to join the previous tier
* `%karma_player_previous_tier_maximum%` : Replaced by the maximum amount of karma to join the previous tier
* `%karma_player_previous_tier_display%` : Replaced by the previous tier display of the player
* `%karma_player_previous_tier_short_display%` : Replaced by the previous shortened tier display of the player
* `%karma_player_diff%` : Difference between actual player karma and his previous karma value
* `%karma_player_wanted_status%` : Show the status of the player, wanted or innocent (defined in the lang file)
* `%karma_player_wanted_status_short%` : Show the player wanted status, shortened version (defined in lang file)
* `%karma_player_wanted_time%` : Shows the timestamp of the wanted time end for the player
* `%karma_player_wanted_time_display%` : Formatted like in the config.yml, display the player end wanted time. If the player never attacked someone, it will be displayed N/A
* `%karma_player_wanted_time_delay%` : Shows the time left of a wanted player in ticks
* `%karma_player_wanted_time_delay_display%` : Formatted like in the config.yml (general.countdown), display the player wanted time left. If player is not WANTED, shows "-".

### LOCAL PLACEHOLDERS
* `%timestamp%` : The actual timestamp of the server
* `%player%` : Shows the player name. If you place it before a command line, the command will launch the command. You may use it with a message placeholder that you can read below
* `%msg%` : At the beginning of a command and following %player%, sends the message to the player in chat
* `%msg-actionbar%` : At the beginning of a command and following %player%, sends the message to the player in the actionbar
* `%msg-title%` : At the beginning of a command and following %player%, sends the message to the player as a title.
* `%msg-subtitle%` : anywhere after a %msg-title% in the same line, everything after %msg-subtitle% will be sent in subtitle.

The duration of a title/subtitle is defined here, in ticks:

```yaml
#config.yml
general:
  title:
    fade-in: <int>
    stay: <int>
    fade-out: <int>
```