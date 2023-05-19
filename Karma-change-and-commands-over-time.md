Disabled by default, this feature will alter the karma of every connected player over time.

It can be really useful if you manage to create a GTA-like server: depending of how you handle your config, you can slowly decrease or increase the players karma to lower is wanter level to let the police forgive him.
It can also be used to stabilize the karma to a middle or bring back players karma from big (negative or positive amounts) to a less extreme amount of karma over time.


```yaml
#config.yml
overtime:
  enable: true
  loops:
    loopName: #name it however you want
      timers:
        first: <long> # First timer, generally longer or equal to the NEXT.
        next: <long>  # Timer after first occurence. Generally shorter or equal
      requirements:
        karma:
          minimum: <double> #Ignored if empty
          maximum: <double> #ignored if empty
        online: <boolean> #true by default
        offline: <boolean> #false by default
      amount: <double> #0 by default. If offline is true, applies for every delays reached
      commands: <String[]> #ignored if empty. If offline is true, applies only once on reconnection.
```

***
HOW DOES IT WORKS ?

You can create as many loop as you want.

You can put timers (in seconds). First timer will be used, then Next timer until a reset happens.
You can apply requirements such as :
* The minimum and/or maximum karma of player). (none by default)
* Player must be connected (true by default)
* Player must be disconnected (false by default) (It'll apply karma changes depending of the occurence between the last connexion.
* If both connected and disconnected are true, it will work everytime.
Put an amount of karma to add / remove (it will stop at minimum karma or maximum karma if set.
commands compatible with placeholders (on disconnect, will be sent only ONCE)