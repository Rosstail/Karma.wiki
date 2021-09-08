HOOK INTO KARMA

You can add Karma as a dependency in Maven projects by adding it as dependency in your dependencies:

```
<dependency>
  <groupId>com.github.Rosstail</groupId>
  <artifactId>karma</artifactId>
  <version>VERSION</version> <!--Minimum 1.7.2-->
</dependency>
```

***

EVENTS

* PlayerKarmaChangeEvent
  > Cancellable
* PlayerKarmaHasChangedEvent
* PlayerKarmaTierChangeEvent
* PlayerKarmaTierHasChangedEvent
* PlayerOverTimeResetEvent
  > Cancellable
* PlayerOverTimeHasResetEvent
* PlayerOverTimeTriggerEvent
  > Cancellable
* PlayerOverTimeHasTriggeredEvent