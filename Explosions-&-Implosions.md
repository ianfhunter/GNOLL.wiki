# Traditional Explosions

When a dice is marked as Exploding ("!"), if it rolls its maximum value, we will reroll it one again and add the result. If it keeps hitting the max value, we keep rolling.

> Note: If you want to only re-roll once, look at "Rerolling" below instead.

## Multiple Explosions
Note: if you explode multiple dice, they will be grouped together as a condition for explosion:

```2d3! -> Explodes on (3)(3)```

If you want to explode them individually try:

```d3! + d3! -> Explodes on (3) and Explodes on (3)```

# Penetrating Explosions
When an explosion is set off, the range of the next dice is reduced by 1.
e.g. d8,d7,d6,d5,d4,d3,d2,1


# Diminishing Explosions
When an explosion is set off, we roll a smaller dice each time.
e.g. 1d20,1d12,d10,d8,d6,d4

As this system is not locked into particular rpg sets, you must define these in a variable. This also gives the option of incrementing explosions and non-directional explosions.
> d20![d12,d10,d8,d6,d4]

We recommend creating a macro for common use cases:
$DND_5E_EXPLOSION_SET=d12,d10,d8,d6,d4 ; d20![$DND_5E_EXPLOSION_SET]


```
   GM: You've come to a dead end, but the wall is lined with explosives from the goblin's mining equipment.
   Grindon The Brave: I throw a match
   GM: Oh.. Okay.. Roll a d3 and make it an exploding dice.
   Grindon The Brave: Hmm.. Maybe I should have been a little more cautious.. "d3!"
   GNOLL: [14]
   GM: The explosion blasts you back into the last room. You take 14 damage and your ears ring.
   Grindon The Brave: Ouch! 
```
> What the dice here was roll several max values (3,3,3,3) and finally a 1. A max value triggers another roll to be added on.


# Imploding dice

There is no consistent standard for imploding dice. Here are a few candidates:
 - [Inverse Explosion - Rerolling when not matching your number](https://www.welshpiper.com/imploding-dice/)
 - [Negative Explosion](http://www.firehawkgames.biz/?qa_faqs=what-is-an-imploding-dice-roll)

## Inverse Explosion
This seems an unlikely usecase as it involves many rolls, and at a tabletop, that's not quite feasible. Until this is clarified, it is deemed out of current version scope

## Negative Explosion
This can be triggered with "~" instead of "!". It activates on the lowest number match rather than the highest. The rerolled values are subtracted from the total.
