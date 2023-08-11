There is multiple ways to store the data of a player.

```yaml
#config.yml

storage:
  type: LiteSQL # LiteSQL (local storage), MySQL, MariaDB, MongoDB
  host: <string>
  port: <int>
  database: <string>
  username: <string>
  password: <string>
  save-delay: <float>
```
The data of a player will be saved upon:
* Player connection
* Player disconnection
* All players upon server closure / plugin reload
* Edit command on a disconnected player
* All players every `storage.save-delay` seconds. (Default 300 secondes/ 5 minutes)

Table structure if you need to update it
```sql
CREATE TABLE `karma` (
  `uuid` varchar(40) NOT NULL,
  `karma` float NOT NULL DEFAULT '0',
  `previous_karma` float NOT NULL DEFAULT '0',
  `tier` varchar(50) DEFAULT NULL,
  `previous_tier` varchar(50) DEFAULT NULL,
  `wanted_time` bigint UNSIGNED NOT NULL DEFAULT '0',
  `is_wanted` tinyint(1) NOT NULL DEFAULT '0',
  `last_update` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

***
## LiteSQL (local file) :

Without chosen database, the data will be saved in the LiteSQL file `plugins/Karma/playerdata/playerdata.db`. You can clone it and rename to make some local backups.
LiteSQL should be only used for test servers or with low populations.

***
## Dedicated database :

You can choose the database type between MySQL, MariaDB, MongoDB. These database will use host, port, database name, database username and optional database username password.