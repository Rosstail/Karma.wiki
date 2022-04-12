## CHECK COMMANDS

/karma                          : karma (default)      : Displays help

/karma help                     : karma.help (default) : Displays help

/karma check                    : karma.own (default)  : Shows the player his karma and tier. Player only.

/karma check [player]           : karma.other (OP)     : Shows the karma of the targetted player and his tier to the sender.

/karma wanted check             : karma.wanted.own (default)  : Shows the player his wanted status and tier. Player only.

/karma wanted check [player]    : karma.wanted.other (OP)     : Shows the wanted status of the targetted player and his tier to the sender.

/karma calculate [expression]   : karma.calculate (OP) : Calculate an expression and send back the result.

***

## EDITION COMMANDS


These commands edit the player's karma. The boolean value at the end (true/false, TRUE by default) determines if the player overtime countdown must be reset.

* /karma set [player] [double] (boolean)    : karma.set (OP)       : Set the karma of targetted player to the value.

* /karma add [player] [double] (boolean)   : karma.add (OP)       : Add the value to the karma to the targetted player.

* /karma remove [player] [double] (boolean) : karma.remove (OP)    : Remove the value of the karma to the targetted player.

* /karma reset [player] (boolean)           : karma.reset (OP)     : Set the karma of targeted player to the default karma value.

* /karma wanted set [player] [expression]    : karma.wanted.set (OP)       : Set the wanted time of targeted player to the value.

* /karma wanted add [player] [expression]   : karma.wanted.add (OP)       : Add the value to the wanted time to the targeted player.

* /karma wanted remove [player] [expression] : karma.wanted.remove (OP)    : Remove the value of the wanted time from the targeted player.

* /karma wanted reset [player]           : karma.wanted.reset (OP)     : Set the karma of targeted player to the 01-01-1970 at 00:00.

* /karma reload                        : karma.reload (OP)    : Reload the karma configuration files


                                : karma.immune (None)  : Immune the player to karma changes from fights
                                : karma.* (OP)         : Grants all permissions