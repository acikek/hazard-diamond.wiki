The config file can be found at `config/hdiamond.json`. It is created with default values on startup if the file doesn't exist.

Currently, there is only one config value: `renderFull`. This controls whether the Hazard Diamond numerals and special symbols should render on the entity in-world instead of exclusively in the interact screen. This value is `true` by default.

### Example

```json
{
  "renderFull": true
}
```

If you have [ModMenu](https://modrinth.com/mod/modmenu) and [YetAnotherConfigLib](https://modrinth.com/mod/yacl) installed, you can change this value in-game.