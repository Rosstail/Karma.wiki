The karma is a score that can be used to determinate in which Tier a player is. You can use any numerical value (negative, absolute, decimals...).

```yaml
#config.yml
karma:
  default: <double> #The default amount of karma of a new player, it is also used on the /karma reset command.
  minimum: <double> #The minimum amount of karma a player can get
  maximum: <double> #The maximum amount of karma a player can get
```

To avoid problems, if the player karma is outside the min-max range, it will be automatically set on the nearest extreme value.