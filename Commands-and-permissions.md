## KARMA COMMANDS

Default: true

| Syntax | permission | Description |
| ------ | ---------- | ----------- |
| /karma |karma | Displays help |
| /karma help | karma.command.help | Displays help |
| /karma check | karma.command.check.self | Shows the player his karma and tier. Player only. |
| /karma check [player] | karma.command.check.other (OP) | Shows the karma of the targetted player and his tier to the sender. |
| /karma edit set [player] [double] (boolean) | karma.command.edit (OP)| Set the karma of targetted player to the value. |
| /karma edit add [player] [double] (boolean) | karma.command.edit (OP)| Add the value to the karma to the targetted player. |
| /karma edit remove [player] [double] (boolean) | karma.command.edit (OP)| Remove the value of the karma to the targetted player. |
| /karma edit reset [player] (boolean) | karma.command.edit (OP)| Set the karma of targeted player to the default karma value. |

***

## WANTED COMMANDS

Default: true

| Syntax | permission | Description |
| ------ | ---------- | ----------- |
| /karma wanted check | karma.command.wanted.check.self | Shows the player his wanted status and tier. Player only. |
| /karma wanted check [player] | karma.command.wanted.check.other (OP) | Shows the wanted status of the targetted player and his tier to the sender. |
| /karma wanted edit set [player] [expression] | karma.command.wanted.edit (OP)| Set the wanted time of targeted player to the value. |
| /karma wanted edit add [player] [expression] | karma.command.wanted.edit (OP)| Add the value to the wanted time to the targeted player. |
| /karma wanted edit remove [player] [expression] | karma.command.wanted.edit (OP)| Remove the value of the wanted time from the targeted player. |
| /karma wanted edit reset [player] | karma.command.wanted.edit (OP)| Set the karma of targeted player to the 01-01-1970 at 00:00. |

***

## SHOP COMMANDS
Default: true

| permission | permission | Description |
| ---------- | ----------- | ----------- |
| /karma shop (shop]) | karma.command.shop.self | Try to buy a service from karma shop |
| /karma shop [shop] [player] | karma.command.shop.other (OP) | Buy a service from karma shop to a player. Useful if used from items, console, etc. |

***

## SPECIAL COMMANDS AND PERMISSIONS

Default: false

| Command | permission | Description |
| ---------- | ---------- | ----------- |
| /karma calculate [expression] | karma.command.calculate (OP) | Calculate an expression and send back the result. |
| /karma reload | karma.command.reload (OP)| Reload the karma configuration files |
| ---------- | karma.immune | Immune the player to karma changes from fights |
| ---------- | karma.command.* (OP) | Grants all commands permissions (OP) |
| ---------- | karma.* | Grants all permissions |