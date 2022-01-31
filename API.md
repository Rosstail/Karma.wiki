## **HOOK INTO KARMA**

### BE CAREFUL, ACTUALLY YOU HAVE TO DOWNLOAD THE JAR ITSELF, THE REPOSITORY ISN'T AVAILABLE. I'M WORKING ON IT.

You can add Karma as a dependency in Maven projects by adding it as dependency in your dependencies:

POM.xml (maven)
```
<dependency>
  <groupId>com.github.Rosstail</groupId>
  <artifactId>karma</artifactId>
  <version>VERSION</version> <!--Minimum 1.7.2-->
  <scope>provided</scope>
</dependency>
```

Access :
```
    Karma karmaInstance = this.getServer().getPluginManager().getPlugin("Karma");
```
***

## **METHODS**

**PLAYERDATA**
Get the players info (karma, tier, etc)
* `STATIC gets(Player)` - Returns the PlayerData instance of the player
* `STATIC getPlayerList()` - Returns an Map with PlayerData as value from key Player
* `getKarma()` - Returns the player actual karma
* `setKarma(int)` - Set the player new karma
* `getPreviousKarma()` - Returns the player previous karma
* `setPreviousKarma(int)` - Set the player previous karma
* `getTier()` - Returns the tier of player
* `setTier(Tier)` - Set the tier of player
* `getpreviousTier()` - Returns the previous tier of player
* `setpreviousTier(Tier)` - Set the previous tier of player
* `loadPlayerData()` - Replace the datas of player with players data drom database or local files
* `initPlayerData()` - Create player data on database or local files
* `updateData()` - Update player data on database or local files
* `checkTier()` - Check if player must changed tier depending of his karma
* `setUpdateDataTimer(int)` - Create a new timer to update players data on database/local files
* `getWantedTime()` - Returns the player last aggression time
* `setWantedTime()` - Sets the player last aggression to now
* `isWanted()` - Returns if the player is wanted or not
* `setWanted(bool)` - Sets the player in wanted state or not

...

**TIERMANAGER**
Get the tiers list   
* `STATIC getTierManager()` - Returns the Tier manager
* `getTiers()` - Returns the Map with Tier as value from String key
* `getNoTier()` - Returns a fake tier

**TIER**  

Get the infos of a specific tier
* `getName()` - Returns the tier name/id
* `getDisplay()` - Returns the tier display name
* `getMinKarma()` - Returns the minimal karma limit of the tier
* `getMaxKarma()` - Returns the maximal karma limit of the tier
* `getJoinCommands()` - Returns a list of commands when a player joins the tier
* `getJoinOnDownCommands()` - Returns a list of commands when a player joins the tier from a previous one deeper in the tier config list
* `getJoinOnUpCommands()` - Returns a list of commands when a player joins the tier from a following tier in the config list
* `getKilledCommands()` - Returns a list of commands when a player in the tier got killed
***

## **EVENTS**

For every events, you can use the method : 
  * `getPlayer()` - Returns the player

For every cancelleable events, the following methods can be used:
  * `isCancelled()`- Returns if the event has been cancelled
  * `setCancelled(boolean)` - Cancels the event or re-establish it

**PlayerKarmaChangeEvent** (Cancellable)  
  * This event happens when the karma amount of a player changes  
  * Methods  
    `getValue()` - Returns the new karma of the player  
    `setValue(double)` - Changes the new karma of the player  
    `isOverTimeReset()`- Returns if the OverTime of the player must reset  
    `setOverTimeReset(boolean)` Reset the player overtime or not  
    `getCause()` - Returns an Object of what triggered the event (only works for fights at the moment)

**PlayerKarmaHasChangedEvent**  
  * This event happens after the karma amount of a player has been changed  
  * Methods  
    `getValue()` - Returns the new karma of the player  
    `isOverTimeReset()` - Returns if the OverTime of the player must reset  
    `getCause()` - Returns the instance of `PlayerKarmaChangeEvent` that triggered this event

**PlayerKarmaTierChangeEvent**  
  * This event happens if the new karma of a player reaches another tier.  
  * Methods  
    `getTier()` - Returns the new tier of the player  
    `setTier(Tier)` - Changes the new tier of the event

**PlayerKarmaTierHasChangedEvent**  
  * This event happens after the player changed tier  
  * Methods  
    `getTier()` - Returns the new tier of the player

**PlayerOverTimeResetEvent** (Cancellable)  
  * This event triggers after the karma has been changed  
  * Methods  
    `getTriggerID()` - Returns the new trigger ID  
    `setTriggerId(int)` - DO NOT USE WITHOUT PRECAUTIONS, changes the players countdown and reset it

**PlayerOverTimeHasResetEvent**  
  * This event triggers once the player overtime countdown has been reset  
  * Methods  
    `getTriggerID()` - Returns the new trigger ID

**PlayerOverTimeTriggerEvent** (Cancellable)  
  * This event triggers when the player overtime countdown triggers

**PlayerOverTimeHasTriggeredEvent**  
  * This event triggers once the Player overtime countdown has been triggered

**PlayerWantedChangeEvent** (Cancellable)
  * This event happens when the player see is wanted time change.

**PlayerWantedHasChangedEvent**
  * This event happens when the player's wanted time has been changed.

**PlayerWantedPeriodStartEvent** 
  * This event triggers when the player enter the Wanted status

**PlayerWantedPeriodRefreshEvent** 
  * This event triggers when the player re-enter the Wanted status while being already in Wanted Status. It can also occures if the player connect to the server while his Wanted Time stills active

**PlayerWantedPeriodEndEvent**
  * This event triggers when the player exits Wanted status