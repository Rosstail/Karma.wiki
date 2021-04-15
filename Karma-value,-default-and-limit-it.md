The karma is a score that can be used to determinate in which Tier a player is. You can use any numerical value (negative, absolute, decimals...).

```yaml
#config.yml
karma:
  default:       0.0 #The default amount of karma of a new player, it is also used on the /karma reset command.
  minimum: -300000.0 #The minimum amount of karma a player can get
  maximum:  300000.0 #The maximum amount of karma a player can get
```

To avoid problems, if the player karma is outside the min-max range, it will be automatically set on the nearest extreme value.