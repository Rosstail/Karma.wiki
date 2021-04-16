This system will able you to increase or reduce the risks of if karma changes when players fights, depending of time. This feature can be used with the worldguard's regions fight system.

```yaml
#config.yml
times:
  use-both-system-and-worlds-time: <String> #can be replaced by WORLDS, SYSTEM and BOTH or NONE
  worlds-times: #use the time where the attacker / killer is You can add all the time-X you want with custom name
    time-1:
      start-time: <String> #format "HH:mm"
      end-time: <String> #format "HH:mm"
      rate: <int>
    time-2:
      start-time: <String>
      end-time: <String>
      rate: <int>
    etc...
  system-times: #use the server real life time. You can add all the time-X you want, with custom name
    time-1:
      start-time: <String> #format "HH:mm"
      end-time: <String> #format "HH:mm"
      rate: <int>
    time-2:
      start-time: <String>
      end-time: <String>
      rate: <int>
    etc...
```

The `rate` is in percentage : by default, the rate is 100.

World time uses the world where the attacker is.
System-Time uses server time system.
If the player has attacked while both a system time range and a world system time, the risks will be merged.

You must write the `start-time` and `end-time` like "09:16" or "13:34", no matter if it is worlds time, system time or both. You can put the start-time after the stop-time if you want to set a whole night period.