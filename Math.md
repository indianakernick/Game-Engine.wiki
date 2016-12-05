# The Math Module
Here you'll find some utilities for doing math that might be useful in making a game.

## Constants
Some math constants. The most useful of them is probably PI. I've included various fractions and multiples of it. The Square root of 2 might might also be useful. The others are there simply because I knew of them!

## Angle Contants
Some constants for converting between angle units (Radians, Degrees) as well as literals that convert their argument to radians.

## Byte Constants
Some constants for converting between byte units (Kilobytes, Megabytes, Gigabytes) as well as literals that convert their argument to bytes.

## SI Constants
Some constants for converting between SI units (Kilo, Mega, Giga) as well as literals that convert their argument to single units.

## Unit Contants
Some constants for converting between any units. So far all I have is metric and imperial length units which are...
* Meter
* Inch
* Foot
* Yard
* Mile

## Clamp
A function to clamp a value between a range as well as functions to clamp a value using only lower or only upper bounds.

##  Factorial
A function to calculate the factorial of a number as well as a template to calculate the factorial of a template argument. I doubt this will be of any use to anyone!

## Format
Some functions to produce "c-strings" from unsigned integers. I originally wrote these functions for viewing memory thats why they only work on unsigned integers. I also wanted them to be crazy fast, thats why I let the caller copy the string if they need to. 

A few of the functions became redundant after I wrote the `any<uint8_t BASE>` function. I tried to write a `any<uint8_t BASE, uint8_t PADDING = 0>` function but I found out that "function template partial specialisation is not allowed" for some reason so I'll have to wait for `if constexpr (PADDING == 0)` to be legal.

The pointer returned from these functions points to static memory so you'll have to copy it if you want to save it for later.  You may also allow the std::string constructor copy it onto the heap for you!

## Interpolate
Some functions that are invaluable for animation. 

### lerp/invLerp
`lerp` doesn't need explaining but `invLerp` might. I only wrote this after I made Space Invaders in JavaScript for a school assignment. I used it to calculate the health in range `[0,1]` of a block using the number of bullets that hit it. I'll explain what it does in terms of `lerp`...

`double invLerp(TYPE value, TYPE from, TYPE to)` calculates `t`

`TYPE lerp(double t, TYPE from, TYPE to)` calculates `value`

### norm/normMirror
`norm` simply normalizes `t`. In other words, removes the integer part of the number. So `1.25` becomes `0.25` and `-2.6` becomes `0.4`. For negatives the fraction part is inverted.
`normMirror` is similar to `norm` but odd integers are mirrored. So '1.25` becomes `0.75` and `-2.6` becomes `0.6`. The values for negatives are a bit weird. Just trust me that they are correct! (graph them if you don't think they are correct).

### Curves
The functions that follow in the file transform `t` to produce a nice curve. These are perfect for producing beautiful animations. I must give credit to **Gre - easings.js** for `quad`, `cubic`, `quart`, `quint`.

## Pow
Some functions and a template to calculate exponents. The functions don't need explaining but the template might. Its invoked like this `Math::Pow<8>::calc(2)` which will calculate `2` to the `8`. A smart compiler should be able to recursively inline the calls to `calc` (because the recursion is static) to produce the code `2*2*2*2*2*2*2*2`. My benchmarks confirmed that `Math::Pow` is faster than `std::pow` but `std::pow` works with a run-time, float exponent.

## Scale
Scales values from some range to another. If the values are already in the range `[0,1]` then you can use `toRange` and if they're being scaled to the range `[0,1]` then use `fromRange`.

## int128
If you compiler supports 128-bit integers then you can use them as if they were any other integer. If defines `__INT128_TYPE__` and `__UINT128_TYPE__` (as with the other integer types) if your compilers supports them. It also defines `int128_t` and `uint128_t` so you can use the types. There are some literals `_i128` and `_u128` for producing literals of the 128-bit type.

I don't really think theres much reason for this header. The only reason it exists is because I found out that GCC has `__int128` and I got all excited wrote some literals! But later I realised that you'll never need that many bits.