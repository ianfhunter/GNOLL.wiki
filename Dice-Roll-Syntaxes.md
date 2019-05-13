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
 - Add (+)
 - Subtract (-)
 - Multiply (*)
 - Divide (Two variants, rounding up(|) and rounding down(/))
 - Modulo (%)
 - Brackets (())

## Dropping Values

You might want to roll two dice and choose the higher or lower of the two in order to give you an *advantage* or *disadvantage*

There isn't a consistent way to express this, so we have support for three major variants:
- *Standard* Notation : 2d20H, 2d20L
- *RoleGate* Notation : 2d20kh, 2d20kl
- *Drop* Notation : 2d20Dl, 2d20Dh

## Exploding Dice

### Traditional Explosions

When a dice is marked as Exploding ("!"), if it rolls its maximum value, we will reroll it one again and add the result. If it keeps hitting the max value, we keep rolling.

> Note: If you want to only re-roll once, look at "Rerolling" below instead.

### Diminishing Explosions
When an explosion is set off, we roll a smaller dice each time.
e.g. 1d20,1d12,d10,d8,d6,d4

As this system is not locked into particular rpg sets, you must define these in a variable. This also gives the option of incrementing explosions and non-directional explosions.
> d20![d12,d10,d8,d6,d4]

We recommend creating a macro for common use cases:
$DND_5E_EXPLOSION_SET=d12,d10,d8,d6,d4 ; d20![$DND_5E_EXPLOSION_SET]

### Imploding dice

There is no consistent standard for imploding dice. Here are a few candidates:
 - [Inverse Explosion - Rerolling when not matching your number](https://www.welshpiper.com/imploding-dice/)
 - [Negative Explosion](http://www.firehawkgames.biz/?qa_faqs=what-is-an-imploding-dice-roll)

#### Inverse Explosion
This seems an unlikely usecase as it involves many rolls, and at a tabletop, that's not quite feasible. Until this is clarified, it is deemed out of current version scope

#### Negative Explosion
This can be triggered with "~" instead of "!". It activates on the lowest number match rather than the highest. The rerolled values are subtracted from the total.

### Rerolling
Rerolling is often based on conditions (e.g. reroll if result is a 1). There are two options when using these conditions
 - Reroll once 
 - Reroll until the condition is no longer true.

We represent these as "r" and "R" respectively.

## Repeat Dice Rolls
If you wish to run the same thing several times, you can use "xN" to re-do an operation. Note that this will produce N results, not 1.

## Counting Successes

In several games, the rolls may not be a matter of *if* your total of rolls is good, but *how many* good rolls you have.
For this, we count the number of successes, according to a criteria. By default a max-face value is assumed to be a success, but you can change this, much like other condition changes.

> 100dFc - Count how many Fate dice are +

## Conditional Rolling

Some systems may get you to roll subsequent rolls on certain conditions. For example, if you roll a 1 on a d20, maybe your magic spell explodes, causing 1d6 damage to everyone around them. To express this we use conditions.

These follow a *ternary* syntax, which is to say:
> initial_roll_and_condition[do_if_condition_met|otherwise_do_this]
> d20#1[d6|p]

There are some key-letters which may be used:
 - **P** - Persist. Use the initial Roll again
 - **S** - Scrap. Remove the initial roll (if there is no other value mentioned, 0 will be the result value) 

Y