### Select lang file

```yaml
#config.yml

locale:
  lang: <String> #only name file without extension.
```

Edit `locale.lang` with the language you want: if your file in lang/ is named `en_EN.yml`, put `en_EN` inside.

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

### Fallback system

Karma possesses a fallback system for the lang files. If your lang file is unknown or misconfigured, the default en_EN.yml file will be used instead.

In the case you use an edited/custom file missing some critical text entries, these critical lines will use the default en_EN.yml file to avoid errors. If the entries are empty and not critical, no message will be sent (report any error message. This is not normal). 

***

### Colours

You can use both types of colours in the plugin, Minecraft color codes and Hex colours:
* [Minecraft Color codes](https://www.digminecraft.com/lists/color_list_pc.php) Put the code before (or inside) the text you want
* Hex colors (1.16+): put `{#RRGGBB}` before or inside the text that you want. [Help for HEX colors](https://marketing.istockphoto.com/blog/hex-colors-guide/)

Karma provides some custom placeholders that you can use both in karma itself or on any other plugin if you have PlaceHolderAPI on the server.

### PLACEHOLDERS

You can use both local placeholders and PAPI placeholders in Karma.
* To use karma placeholders locally (in karma configs, lang files etc), the structure will be `[placeholder]`
* To use karma placeholders elsewhere (through PAPI), the structure will be `%karma_placeholder%`

DO NOT ADD KARMA TO PAPI ECLOUD, ELSE YOU'LL HAVE SOME CONFLICTS

***

#### Generic placeholders

* `player` : Placed at the beginning of a command, the player will send it. if set before a [msg-*] placeholder, he will become the receiver of the message.
* `[now]` : The actual timestamp of the server
* `[msg]` : At the beginning of a command and following %player%, sends the message to the player in chat
* `[msg-actionbar]` : At the beginning of a command and following %player%, sends the message to the player in the actionbar
* `[msg-title]` : At the beginning of a command and following %player%, sends the message to the player as a title.
* `[msg-subtitle]` : anywhere after a %msg-title% in the same line, everything after %msg-subtitle% will be sent in subtitle.

The duration of a title/subtitle is defined here, in ticks:

```yaml
#config.yml
locale:
  title:
    fade-in: <int>
    stay: <int>
    fade-out: <int>
```

#### Player placeholders

In PvE or PvP features, the the "player" in placeholder must be replaced by either "attacker" or "victim". Example: `[player_karma]` will become `[attacker_karma]`.

* `[player]` : displays player name
* `[player_uuid]` : Displays player UUID.
* `[player_status]` : Displays if player is connected or not.
* `[player_last_update]` : Displays the latest time the player's karma data has been updated.

* `[player_karma]` : Replaced by the player amount of karma. Formatted through `locale.decimal-display`
  * `[player_karma_int]` : Display the number without decimals
  * `[player_karma_abs]` : Display the value as positive
  * `[player_karma_abs_int_abs]` : Display positive value without decimals

* `[player_previous_karma]` : Replaced by the player amount of karma. Formatted through `locale.decimal-display`
  * `[player_previous_karma_int]` : Display the number without decimals
  * `[player_previous_karma_abs]` : Display the value as positive
  * `[player_previous_karma_int_abs]` : Display positive value without decimals

* `[player_karma_diff]` : Replaced by the player `karma - previous karma`. Formatted through `locale.decimal-display`
  * `[player_karma_int_diff]` : Display the number without decimals
  * `[player_karma_abs_diff]` : Display the value as positive
  * `[player_karma_abs_int_abs_diff]` : Display positive value without decimals

* `[player_tier]` : Shows the tier identifier of player.
  * `[player_tier_display]` : Shows the tier display.
  * `[player_tier_short]` : Shows the tier shortened display.
  * `[player_tier_minimum_karma]` : Shows the minimum karma of the player tier.
  * `[player_tier_maximum_karma]` : Shows the maximum karma of the player tier.

* `[player_previous_tier]` : Shows the tier identifier of player.
  * `[player_previous_tier_display]` : Shows the tier display.
  * `[player_previous_tier_short]` : Shows the tier shortened display.
  * `[player_previous_tier_minimum_karma]` : Shows the minimum karma of the player previous tier.
  * `[player_previous_tier_maximum_karma]` : Shows the maximum karma of the player previous tier.

* `[player_wanted_status]` : Shows the innocent/wanted state display.
  * `[player_wanted_status_short]` : Shows the shortened innocent/wanted state display.

* `[player_wanted_time]` : Shows the timestamp of wanted time expiration. Formatted through `locale.decimal-display`
  * `[player_wanted_time_display]` : Shows the timestamp of wanted time expiration formatted with the lang file countdown.
  * `[player_wanted_time_delay]` : Shows the amount of time left in milliseconds. Formatted through `locale.decimal-display`
  * `[player_wanted_time_delay_display]` : Shows the amount of time left formatted with the lang file countdown.

***

#### Eval placeholders

This is a far from perfect beta feature and a bit special. The placeholder is `[eval_CONTENT]` where `CONTENT` is what you want to calculate. it can use local placeholders and MAYBE papi placeholders. No space is allowed inside `CONTENT`.

If you want to use this placeholder in another plugin, use `%karma_eval_([CONTENTS])%` where contents DO NOT USE `%` characters. 

* `[eval_content]` : returns the result of content, formatted through `locale.decimal-display` : `[eval_1/7]` -> `0.14` (if decimal-display is 2)
  * `[evalint_content]` : returns the result without decimals.
  * `[evalfloat_content]` returns the result of content, limited to 6 decimals.
  * `[evalformat_content]` : returns the result of content, formatted through `locale.decimal-display` : `[eval_1/7]` -> `0.14` (if decimal-display is 2)