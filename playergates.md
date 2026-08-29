"playergates" is an object in your `configucast.json` that lets you define an advancement for Hex Casting patterns to be locked behind. Any attempt to cast those patterns will result in a mishap, until the caster has that advancement! In casting environments with no player (i.e. unbounded Cleric Impeti) this object will not function at all.  

Example `configucast.json` to gate [Break Block](https://hexcasting.hexxy.media/v/0.11.4/1.0/en_us/#patterns/spells/blockworks@hexcasting:break_block) behind [being able to healthcast](https://hexcasting.hexxy.media/v/0.11.4/1.0/en_us/#basics/start_to_see):
```json
{
    "playergates": {
        "hexcasting:break_block": "hexcasting:opened_eyes"
    }
}
```