`playerlessgates` is an array in your `configucast.json` that allows you to completely disallow casting environments without players (i.e. unbound Cleric Impeti) from casting certain patterns. Any playerless casting environments that attempt to execute the patterns in this array will mishap.

`configucast.json` example that blocks [Place Block](https://hexcasting.hexxy.media/v/0.11.4/1.0/en_us/#patterns/spells/blockworks@hexcasting:place_block) from being cast by playerless casting environments:
```json
{
    "playerlessgates": [
        "hexcasting:place_block"
    ]
}
```