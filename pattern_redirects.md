As of v1.2.0, Configu-cast allows the datpack-maker to change the patterns that map to specific actions.  
An example `configucast.json` that only makes use of this one feature is provided below:
```json
{
    "pattern_redirects": {
        "hexcasting:break_block": {
            "stroke_order": "wwa",
            "start_dir": "ne"
        }
    }
}
```
Here, `stroke_order` is simply the new angle signature that will override the old. In case you don't know how that works, it's `aqwed` where:
- `a` = sharp left
- `q` = soft left
- `w` = forward
- `e` = soft right
- `d` = sharp right

Meanwhile, `start_dir` is which direction the pattern should start in. This is used to display the pattern in the book, in scrolls (though I'm... Not quite sure how Great Spells interact with this system), etcetera. This has no effect on how to draw a pattern. Here:
- `nw` = Start the pattern with its first line going north-west
- `ne` = North-east
- `e` = East
- `se` = South-east
- `sw` = South-west
- `w` = West

Something to note: If you map one action, say, Impulse, to the same pattern as another action, say, Ignite, then drawing that pattern will always only result in Impulse being triggered rather than Ignite.  

As of Configu-cast 1.3.0, this feature also works with per-world patterns! Similar to normal pattern redirection the effects are supposed to be immediate as well, so there should be no need to create a new world, rejoin, or do anything beyond reloading your datapack if you make any changes.