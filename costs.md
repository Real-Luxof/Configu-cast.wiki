`costs` is an object in your `configucast.json` that lets you MODIFY PATTERN COSTS. This is the main feature of Configu-cast and the one I poured the most work into. Likewise, it's also going to need the most explanation!  

example:
```json
{
    "costs": {
        "hexcasting:break_block": "random(5)"
    }
}
```
This `configucast.json`, as seen clearly, makes Break Block cost a random amount from 0-5, in Amethyst Dust.  
This means exactly what you think it means. Yes, you can put math in these strings.
```json
{
    "costs": {
        "hexcasting:break_block": "len($1) / 100"
    }
}
```
[Greater Teleport](https://hexcasting.hexxy.media/v/0.11.4/1.0/en_us/#patterns/great_spells/teleport), but it costs a hundredth of the length vector to teleport the given entity by! Indeed, math exists here!  
  
  
But really though, what are the rules? What is `$1`? What functions does this support?  
## 1. Types
This equation parser supports a few types, At the very least, the user has just enough power to remake every cost formula in Hex Casting with only this addon, no matter how complex.
### Number
Just your regular numbers! Not much elaboration required here. `0` is considered `False` wherever booleans are required. Any comparison operators yield `1` or `0` for `True` and `False`.
### String
Because NBT requires something to index!  
Strings can be defined like `"this"`.  
To access a slice of a string, you may use square brackets! Square brackets can have entire equations nested within them. In the case of strings, they must return two terms! Like this: `"this"[1 3]` -> `"hi"`.
### Vector
Vectors are-- you're a hexcaster, you know what these are.

## 2. Operators
The operators supported by this interpreter, sorted in order of precedence, are:
- ^ (exponentiation)
- *, /, % (multiply, divide, modulo)
- +, - (add, sub)
- <<, >> (bitsheft left, bitshift right)
  - these two need integer arguments on both sides!
- <, > (less than, greater than)
- <=, >= (less than or equal to, greater than or equal to)
- instanceof (checks the type of a term in the equation: `{NUMBER}`, `{STRING}`, `{VEC}`, or `{NBT}`)