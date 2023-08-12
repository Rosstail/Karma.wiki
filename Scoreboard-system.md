The scoreboard system is available but actually only through PAPI and not natively in karma. This ables to see the people with the higher and lower amount of karma in your server.

You can define the limit of the toplist and bottomlist in the config.yml, at `general.topscore-limit`.

Special placeholders are used for the topscore, `%karma_placeholder_X% format, then with X as position of player in the scoreboard.
Position 1 with the Top scoreboard is the player with the highest amount of karma on the server, on Bottom scoreboard it will be the player with the least amount of karma.

#### Placeholders
* `%karma_scoreboard_bottom/top_karma_X%` Shows the player amount of karma, formatted by the config.yml
  * `%karma_scoreboard_bottom/top_karma_int_X%` Shows the player amount of karma without decimals
  * `%karma_scoreboard_bottom/top_karma_abs_X%` Shows the player absolute amount of karma, formatted by the config.yml
  * `%karma_scoreboard_bottom/top_karma_int_abs_X%` Shows the player absolute amount of karma without decimals

* `%karma_scoreboard_bottom/top_karma_tier_X%` Shows the tier depending of player karma (useful on disconnected players)
  * `%karma_scoreboard_bottom/top_karma_tier_display_X%` Shows the tier display depending of player karma
  * `%karma_scoreboard_bottom/top_karma_tier_display_short_X%` Shows the shortened tier display depending of player karma

* `%karma_scoreboard_bottom/top_status_display_X%` Shows the wanted/innocent status displayed
  * `%karma_scoreboard_bottom/top_status_display_short_X%` Shows the shortened wanted/innocent status displayed

* `%karma_scoreboard_bottom/top_tier_X%` Shows the tier at the moment of their last disconnection (or current if connected). Not really an exact science.
  * `%karma_scoreboard_bottom/top_tier_display_X%` Shows the tier display
  * `%karma_scoreboard_bottom/top_tier_display_short_X%` Shows the shortened tier display