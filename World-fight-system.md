The world fight system is a feature to enable or disable fights features in specific worlds. This feature is disabled by default, then fights features are enabled in all worlds.

```yaml
#config.yml
world-fight-system:
  enable: <boolean> # if disabled, it will use every worlds of the server. if enabled, it will filter with the worlds list below
  black-list: <boolean> #Enable this feature to write in the world list only the worlds where fight system will NOT be used
  worlds: #Write the world name on each lines
    - <String>
    - <String>
    - <String>
    - etc...
```