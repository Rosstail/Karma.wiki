## CHECK COMMANDS

Default: true

| Syntax | permission | Description |
| ------ | ---------- | ----------- |
| /karma |karma | Displays help |
| /karma help | karma.command.help | Displays help |
| /karma check | karma.command.self | Shows the player his karma and tier. Player only. |
| /karma wanted check | karma.command.wanted.self | Shows the player his wanted status and tier. Player only. |
| /karma check [player] | karma.command.check.other (OP) | Shows the karma of the targetted player and his tier to the sender. |
| /karma wanted check [player] | karma.command.wanted.other (OP) | Shows the wanted status of the targetted player and his tier to the sender. |
| /karma calculate [expression] | karma.command.calculate (OP) | Calculate an expression and send back the result. |
| /karma shop (shop]) | karma.command.shop | Try to buy a service from karma shop |

***

## EDITION COMMANDS

These commands edit the player's karma. The boolean value at the end (true/false, TRUE by default) determines if the player overtime countdown must be reset.

Default: OP

| Syntax | permission | Description |
| ------ | ---------- | ----------- |
| /karma edit set [player] [double] (boolean) | karma.command.edit | Set the karma of targetted player to the value. |
| /karma edit add [player] [double] (boolean) | karma.command.edit | Add the value to the karma to the targetted player. |
| /karma edit remove [player] [double] (boolean) | karma.command.edit | Remove the value of the karma to the targetted player. |
| /karma edit reset [player] (boolean) | karma.command.edit | Set the karma of targeted player to the default karma value. |
| /karma wanted edit set [player] [expression] | karma.command.wanted.edit | Set the wanted time of targeted player to the value. |
| /karma wanted edit add [player] [expression] | karma.command.wanted.edit| Add the value to the wanted time to the targeted player. |
| /karma wanted edit remove [player] [expression] | karma.command.wanted.edit| Remove the value of the wanted time from the targeted player. |
| /karma wanted edit reset [player] | karma.command.wanted.edit| Set the karma of targeted player to the 01-01-1970 at 00:00. |
| /karma reload | karma.command.reload | Reload the karma configuration files |
| /karma shop [shop] [player]| karma.command.shop | Buy a service from karma shop to a player |

***

# Special permissions

Default: false

| permission | Description |
| ---------- | ----------- |
| karma.immune | Immune the player to karma changes from fights |
| karma.command.* | Grants all commands permissions (OP) |
| karma.* | Grants all permissions |