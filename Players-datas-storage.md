There is two ways to save players datas : local files or database. For each player, the datas are stored at specific moments:
* On the player connexion if he doesn't have any data
* Every X seconds while player is online. The delay between each saves can be configurated in the config.yml with this line :
```yaml
#config.yml
data-save-delay: 300 #in seconds 300 seconds = 5 minutes
```
* When player disconnect

Then, if you want to edit the players data directly on file/database, do it only when they are disconnected: else, the updates will override your edits.

***
LOCAL FILES :

By default, the datas are stored in the plugins/Karma/playerdata/ folder. Each player has his own file with the UUID and YAML format (then UUID.yml) and follow this scheme: 

```yaml
#<player_uuid>.yml, example: 39a3ff28-7f53-4801-8670-5b343d357b4f.yml
karma: 54321.0 #Amount of karma of player
tier: tier+2 #Tier of player
previous-karma: 12345.0 #The previous karma of player
previous-tier: tier+1 #previous tier of player
wanted_time: 0 #Timestamp, the last time the player attacke someone without reason. If 0, the player only defended himself.
```

It is advised to use local files only for some tests or when the server is played with a small amount of people : a big amount of files can slow down the whole plugin.

***
DATABASE :

To save the players data on database, you must edit the config.yml as it follows:
```yaml
#config.yml
mysql:
  active: true #Set it to TRUE to use database, FALSE to use file system instead.
  host: "localhost" #Set "localhost" in local database, put the address if the database is distant
  port: 3306 #By default, every mysql database use 3306. Changes this only if needed.
  database: "database_name" #The name of your database. On distant database, it's often the same as the username.
  username: "root" #The name of your username database. On distant database, it's often the same as the database name.
  password: "" #the password of the user in database. If there is none (often on local), leave it empty ("").
```
and for the last_update, it uses the file save datetime.

Tables on sql server
```
UUID (varchar 40 primary key unique not null)
Karma (double)
Tier (varchar 50)
Previous_Karma (double)
Previous_Tier (varchar 50)
Wanted_Time (Bigint unsigned)
Last_Update (Timestamp not null default current_timestamp)
```