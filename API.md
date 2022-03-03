## **HOOK INTO KARMA**

### BE CAREFUL, ACTUALLY YOU HAVE TO DOWNLOAD THE JAR ITSELF, THE REPOSITORY ISN'T AVAILABLE. I'M WORKING ON IT.

[List of API versions](https://jitpack.io/#Rosstail/Karma)

You can add Karma as a dependency in Maven projects by adding both repository and dependency in the POM.xml (You can use it on Gradle too)

```
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```

```
<dependency>
  <groupId>com.github.Rosstail</groupId>
  <artifactId>karma</artifactId>
  <version>VERSION</version> <!--Minimum 1.10.3-->
  <scope>provided</scope>
</dependency>
```

Access :
```
    Karma karmaInstance = this.getServer().getPluginManager().getPlugin("Karma");
```
***

## **METHODS**

You can access the Karma API using the `KarmaAPI` class.
  * KarmaAPI:
    * getPlayerData(Player) -> PlayerData: If the player isn't in the server list / connected, it will be created.
    * getSetPlayerData(Player) -> PlayerData: Same as getPlayerData but the PlayerData will also be added to the PlayerData map. Be careful.
    * getPlayerDataList() -> Map<Player, PlayerData>: returns the map of active PlayerData on the server.
    * getTierByName(String) -> Tier: Returns the tier corresponding to the String. If the tier doesn't exist, will return the NoTier.
    * getTierList() -> Map<String, Tier>: returns all the tiers.
  
  * PlayerData: Will be written later.
  * Tier: Will be written later.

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