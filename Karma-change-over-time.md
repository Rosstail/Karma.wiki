Disabled by default, this feature will alter the karma of every connected player over time.

It can be really useful if you manage to create a GTA-like server: depending of how you handle your config, you can slowly decrease or increase the players karma to lower is wanter level to let the police forgive him.
It can also be used to stabilize the karma to a middle or bring back players karma from big (negative or positive amounts) to a less extreme amount of karma over time.


```yaml
#config.yml
overtime:
  active: <boolean>
  first-delay: <long> #first occurrence in seconds after a karma change.
  next-delay: <long> #every occurrences in seconds after the first one
  values:
    decrease:
      value: <double> #ignored if not > 0
      limit: <double>
      commands:
        - <String>
        - (etc)
    increase:
      value: <double> #ignored if not > 0
      limit: <double>
      commands:
        - <String>
        - (etc)
```

***
HOW DOES IT WORKS ?

The karma change over time starts like this for each player:

1. The first delay is used (`overtime.first-delay`)
2. Once the first delay is over, performing the karma changes
3. The next delay (`overtime-next-delay`) is used
4. Once the next delay is over, performing the karma changes
5. Back to step 3 indefinitely until disconnection.

This will also send commands compatible with local/PAPI placeholders.

In practice, the step 1 starts on the player connexion and the whole system stops once he disconnect.
Also, there is different ways to restart the system, no matter at which step it is:
* Karma of the player changes after he hits someone
* Karma of player changes after he kills someone
* Karma of player changes after a command