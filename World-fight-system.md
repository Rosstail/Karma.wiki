The world fight system is a feature to enable or disable fights features in specific worlds. This feature is disabled by default, then fights features are enabled in all worlds.

```yaml
#config.yml
worlds:
  enable: <boolean>
  black-list: <boolean>
  worlds:
    - <String>
    - <String>
    - <String>
    - etc...
```

`worlds.enable` : If true, only the worlds listed in `worlds.worlds` will be used by the plugin for fights
`worlds.blacklist` : if true, reverse the selection: the worlds listed in `worlds.worlds` will NOT be used. `worlds.enable` must be set on `TRUE`.
`worlds.worlds` : Add the name of the world into the selection