### Colours

You can use both types of colours in the plugin, Minecraft color codes and Hex colours:
* [Minecraft Color codes](https://www.digminecraft.com/lists/color_list_pc.php) Put the code before (or inside) the text you want
* Hex colors: put `#RRGGBB` before or inside the text that you want. [Help for HEX colors](https://marketing.istockphoto.com/blog/hex-colors-guide/)

Karma provides some custom placeholders that you can use both in karma itself or on any other plugin if you have PlaceHolderAPI on the server.

DO NOT ADD KARMA TO PAPI ECLOUD, ELSE YOU'LL HAVE SOME CONFLICTS

* `%karma_player_karma%` : Replaced by the player amount of karma
* `%karma_player_tier%` : Replaced by the tier identifier of the player
* `%karma_player_tier_display%` : Replaced by the tier display of the player
* `%karma_player_tier_short-display%` : Replaced by the shortened tier display of the player
* `%karma_player_tier_minimum%` : Replaced by the minimum amount of karma to join this tier
* `%karma_player_tier_maximum%` : Replaced by the maximum amount of karma to join this tier
* `%karma_player_previous_karma%` : Replaced by the previous player amount of karma
* `%karma_player_previous_tier%` : Replaced by the previous tier identifier of the player
* `%karma_player_previous_tier_minimum%` : Replaced by the minimum amount of karma to join the previous tier
* `%karma_player_previous_tier_maximum%` : Replaced by the maximum amount of karma to join the previous tier
* `%karma_player_previous_tier_display%` : Replaced by the previous tier display of the player
* `%karma_player_previous_tier_short_display%` : Replaced by the previous shortened tier display of the player
* `%karma_player_diff%` : Difference between actual player karma and his previous karma value
* `%karma_player_last_attack%` : Formatted like in the config.yml, display the last time the player attacked someone else. If the player never attacked someone, it will be displayed N/A