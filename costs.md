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
Vectors are-- you're a hexcaster, you know what these are. Moving on!
### NBT
NBT. You play Minecraft. You know what this is. This is a type that had to be added for things like the subsequent cost in Impulse.
### Type
Defined by putting the starting letters of any type said before between curly braces. `{num}`, `{n}`, `{stri}`, `{typ}`, etcetera all work.
## 2. Operators
The operators supported by this interpreter, sorted in order of precedence, are:
- ** (exponentiation)
- *, /, % (multiply, divide, modulo)
  - indeed, * and / carry the same property they did in Hex Casting for vectors: dot product and cross product.
  - Something of note for multiplying strings by numbers: fractional parts count. `"HI"*2.5` -> `"HIHIH"`.
- +, - (add, sub)
- <<, >> (bitsheft left, bitshift right)
  - these two need integer arguments on both sides!
- <, > (less than, greater than)
- <=, >= (less than or equal to, greater than or equal to)
- instanceof (verify that the lefthand term is the righthand type)
- ==, != (equals, not-equals)
- &, ^, | (bitwise AND, bitwise XOR, bitwise OR)
  - these three need integer arguments on both sides!
- &&, || (logical AND, logical OR)
  - the normal stuff.
- ?, : (Ternary, ternary colon)
  - Ternary operator! This functions like Augur's Exaltation from Hex Casting. Depending on the term before this operator, it will either delete the second or the first arguments provided. See: `random() > 0.5 ? 5 : 10 :` (yes, `:`s are used twice to provide the ends of both arguments) is an equation that has a 50/50 chance of returning `5` or `10`.
## 3. Functions
There are a LOT of these guys.  
In no particular order:
- floor(number)  
- ceil(number)  
- round(number)  
- max(numbers: number...)  
  given any amount of number arguments, returns the biggest one.
- min(numbers: number...)  
  given any amount of number arguments, returns the smallest one.
- log(number: number, base: number)  
- sqrt(number)  
- abs(number)  
  returns the absolute value of the given number.
- signum(number)  
  returns -1 if the given number was negative, 1 if it was positive, 0 if it was 0.
- degrees(radians: number)  
  converts radians to degrees.
- radians(degrees: number)  
  converts degrees to radians.
- root(radicand: number, index: number)  
  takes the `index` root of `radicand`.
- sin(number)  
  returns the Y coordinate of the point on the circumference of a unit circle, with the point's angle from the radius pointing right being the provided argument. It's the trigonometric function sine. [Have this website to learn what those do with a single glance.](https://www.advanced-ict.info/mathematics/trigonometry.html)
- sinh(number)  
  hyperbolic sine.
- arcsin(number)  
  inverse of `sin(number)`.
- cos(number)  
  returns the X coordinate of the point on the circumference of a unit circle whose angle from the radius pointing right being the provided argument. It's the trigonometric function cosine.
- cosh(number)  
  hyperbolic cosine.
- arccos(number)  
  inverse of `cos(number)`.
- tan(number)  
  [This diagram on Wikipedia explains these functions pretty well, you know.](https://en.wikipedia.org/wiki/Trigonometric_functions#/media/File:TrigFunctionDiagram.svg)
- tanh(number)  
  hyperbolic tangent.
- arctan(number)  
  inverse of `tan(number)`.
- atan2(y: number, x: number)  
  [Wikpedia article.](https://en.wikipedia.org/wiki/Atan2)
- csc(number)  
  cosecant.
- csch(number)  
- arccsc(number)  
- sec(number)  
  secant.
- sech(number)  
- arcsec(number)  
- cot(number)  
  cotangent.
- coth(number)  
- arccot(number)  
- len(vector)  
  returns the length of the provided vector. This is equal to `sqrt(vector.x**2 + vector.y**2 + vector.z**2)`.
- lenSqr(vector)  
  returns the length of the provided vector, squared. Oftentimes faster than `len` on a computer. Equal to `vector.x**2 + vector.y**2 + vector.z**2`.
- axial(vector)  
  This one's like Axial Purification from Hex Casting.
- hadamard(vector, vector)  
  Multiplies two vectors component-wise.
- num(any)  
  Turns the input into a number. Numbers become numbers, and strings... well, `"1234"` -> `1234`.
- str(any)  
  Turns the input into a string.
- vec(number, number, number)
  Creates a vector out of the provided 3 numbers.
- loop(initial, condition, step, mapper, accumulator)
  This one's gonna be hard to explain. In fact, I'm gonna have to sit down for this one.  
Ah, better.  
For the more programmer-minded, this function is like making a for-loop and then calling `reduce()` (or, if you're not Java-pilled, `fold()`) on the outputs. Here's an example!
```
loop(
    0,
    $i < $caster.statusEffects.size,
    $i + 1,
    $caster.statusEffects.$i.duration,
    $arg0 + $arg1
)
```
that code is (literally translated) equivalent to this pseudocode:
```java
List<Integer> accumulator = new ArrayList<>();
for (
    int i = 0;
    i < caster.statusEffects.size();
    i = i + 1
) {
    accumulator.add(
        caster.statusEffects.get(i).duration
    );
}

int finalNum = 0;
for (part : accumulator) {
    finalNum = finalNum + part;
}

return finalNum;
```
Understood? No? Okay.  
Here's the whole function signature: `loop(initial, condition, step, mapper, accumulator)`. I'll explain every part of this now.  
1. `initial` spits out a single term once evaluated and that term will be the starting value of `i`. `i` is the variable that will be used in `condition`, `step`, and `mapper`. `i0` is the *current* `i`, while `i1`, `i2`, `i3`, and so on are *previous* `i`s. Any non-existent `i`
2. `condition` is an equation that spits out True or False (any number, or 0). It is evaluated before every iteration of the loop to determine whether or not to continue iterating.
3. `step` is evaluated at the end of every iteration, and it gives the next value of `i` for the next iteration of the loop.
4. `mapper` is evaluated after `condition` and before `step`. It's an equation that returns the next value of `o`. Similarly to `i`, `o0` is the `o` generated by the previous iteration, `o1` is from the one before that, and so on.
5. `accumulator` only starts being evaluated after `condition` returns False once. This function has the variables `arg0` (which is the thing being accumulated into, 0 by default) through `arg`-anynumberhere, and it evaluates over the `o`s that were spit out by `mapper` from start to finish in chunks. The size of these chunks is determined by the highest-numbered `arg`. For example, `$arg0 + $arg1 ? $arg2 : 1 :` evaluates over two `o`s at a time, even if `arg2` isn't used sometimes. It's worth noting that this function in the loop also has access to `i`s and `o`s just like the previous equations!