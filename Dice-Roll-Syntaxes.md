## Basic Dice
### Simple Dice Rolls

 - **1** - Constant Value
 - **d4** - Single Die Roll with 4 Sides _(1,2,3,4)_
 - **1d4** - Single Die Roll with 4 Sides _(1,2,3,4) _
 - **2d4** - Multiple Die Rolls with 4 Sides _(1,2,3,4) + (1,2,3,4) _

For the simple dice roll NdM, the syntax supports:
 - An absence of the value N
 - N for any integer value larger than 0
 - M for any integer value larger than 0.

### Fate Dice

Instead of a normal N-sided dice, your game may use 'Fate'-style dice. These dice are generally 6 sided with the values ('-', '-', ' ', ' ', '+', '+'. (Equivalent to a three sided dice).
Internally these values are treated as -1, 0 and +1.

To use Fate dice, the syntax supports the following:
 - **dF** - a single Fate die
 - **1dF** - a single Fate die
 - **2dF** - multiple Fate die

## Arithmetic

Follows normal conventions
 - Add
 - Subtract
 - Multiply
 - Divide (Two variants, rounding up and rounding down)
 - Brackets

## Exploding Dice

### Traditional Explosions

When a dice is marked as Exploding ("!"), if it rolls its maximum value, we will reroll it one again and add the result.


