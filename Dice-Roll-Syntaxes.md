## Grindon's Tale

```
   GM: Okay, Welcome to the game. Let's get started. You've just received a contract to explore a nearby dungeon. Roll a d5 and it'll take that many days."
   Grindon the Brave: "d5"
   GNOLL: [3]
   GM: Okay, you should have enough supplies for that trip. Saddle up and let's go!
   Grindon the Brave: Onward to adventure! I'll pick up a book in the store to read on the road!
   GM: There's a few book shops around here, That'll be 2d4 gold pieces when you eventually find an interesting one
   Grindon the Brave: "2d4"
   GNOLL: [7]
   Grindon the Brave: "Ugh. Expensive, but it is a signed copy at least!"
```

What will happen next? [Continue to the next chapter!](#)


# Basic Dice

The basic form of a dice roll is _x**d**y_ where _x_, _y_ ∈ ℤ<sup>+</sup>. 

In plain english, this means that _x_ and _y_ are positive whole numbers (e.g. 1, 7, 138). 

The value _x_ is the number of dice that you wish to roll. You can exclude this, and it'll be assumed you mean a single die.

The value _y_ tells us how many sides the dice has. A regular six-sided die can be called a "d6". You can't exclude this value, because we won't be able to tell how many sides the dice has!

## Examples

 - `1` - A Constant Value. It will just return the value "1"
 - `1d4` - A Single Die Roll with 4 Sides. It will return a value between 1 and 4.
 - `d4` - This is the same as above, as _x_ is assumed to be 1.
 - `2d4` - Roll 2 Dice with 4 Sides. It will return a value between 2 and 8. 
 - `d` - This will return an error because there is no y term.


> 🤔 **But... Why?**
>
> The _x_d_y_ notation is one aspect of dice notation that is common for almost every application, so we don't have to make any choices here!

# Zero Bias Notation

It is assumed that the values on a dice start from 1. (e.g. a d6 dice would have values 1,2,3,4,5,6). Zero-Bias notation allows your dice to start from zero instead (e.g. z6 would have values 0,1,2,3,4,5).

Rolling behaviour is identical to using 'd' for symbolic dice.

> 🤔 **But... Why?**
> 
> There is inconsistency in various dice notation on how to represent zero-bias notation.
>
> Alternative representations include using a minus sign[ref](http://hjemmesider.diku.dk/~torbenm/Troll/manual.pdf) (i.e. d-6) but we consider this non-obvious as it could easy mean values from -1 to -6.

# Ranges
`TODO`


```
   GM: Roll three Fate die, if you get a minus, that'll mean you encountered something along the way.
   Grindon the Brave: C'mon dice, I need to get that treasure! "3dF"
   GNOLL: ["+"," ","+"]
   Grindon the Brave: Yes! I'll read a book as I relax on the soothing journey!
```


## Arithmetic

Follows normal conventions
 - Add (+)
 - Subtract (-)
 - Multiply (*)
 - Divide (Two variants, rounding up(|) and rounding down(/))
 - Modulo (%)
 - Brackets (())

```
   GM: You have travelled for 3 days to get to this dungeon, at last you see the entrance, but alas! it is guarded by a goblin!
   Gridon The Brave: I stab him
   GM: Could've just asked him to get through, but okay - Roll to see if you hit
   Grindon The Brave: That's a d20, plus my modifier.. so "1d20+4"
   GNOLL: [16]
   GM: Nice! You Hit! Roll Damage
   Grindon The Brave: Sweet! "1d8+2"
   GNOLL: [7]
   GM: The goblin falls down in a heap. His mouth lets out a small whisper "Mother..."
```

## Dropping Values

You might want to roll two dice and choose the higher or lower of the two in order to give you an *advantage* or *disadvantage*

There isn't a consistent way to express this, so we have support for three major variants:
- *Standard* Notation : 2d20H, 2d20L
- *RoleGate* Notation : 2d20kh, 2d20kl
- *Drop* Notation : 2d20Dl, 2d20Dh


```
   GM: Alright, you step over the goblin's corpse and go inside. There's another one there. He hasn't seen you yet.
   Grindon The Brave: I guess I should have talked to the other one, you were right. This one i will just stealth and put him to sleep.
   GM: It's pretty dark in here, so I'll give you advantage on a stealth roll
   Grindon The Brave: Nice, "2d20kh"
   GNOLL: [20]
   GM: You are the night itself. You take down the goblin before it can even react. 
```

## Exploding Dice

### Traditional Explosions

When a dice is marked as Exploding ("!"), if it rolls its maximum value, we will reroll it one again and add the result. If it keeps hitting the max value, we keep rolling.

> Note: If you want to only re-roll once, look at "Rerolling" below instead.

#### Multiple Explosions
Note: if you explode multiple dice, they will be grouped together as a condition for explosion:

```2d3! -> Explodes on (3)(3)```

If you want to explode them individually try:

```d3! + d3! -> Explodes on (3) and Explodes on (3)```

### Penetrating Explosions
When an explosion is set off, the range of the next dice is reduced by 1.
e.g. d8,d7,d6,d5,d4,d3,d2,1


### Diminishing Explosions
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


```
   GM: Well, you took a load of damage, but you did level up.
   Grindon The Brave: Nice, I get my class feature - I can reroll 1s!
   GM: Do you remember how to do that?
   Grindon The Brave: Yep, I just do a "1d20r#1"
   GNOLL: [9]
   GM: Great. Remember, you could still get a 1 on your second roll.
   Grindon The Brave: Yeah, but then I deserved it.
```

## Repeat Dice Rolls
If you wish to run the same thing several times, you can use "xN" to re-do an operation. Note that this will produce N results, not 1.

## Counting Successes

In several games, the rolls may not be a matter of *if* your total of rolls is good, but *how many* good rolls you have.
For this, we count the number of successes, according to a criteria. By default a max-face value is assumed to be a success, but you can change this, much like other condition changes.

> 100dFc - Count how many Fate dice are +


```
   GM: There's a set of 4 levers on the wall, they seem to control the gate blocking you from the next room
   Grindon The Brave: I randomly pull them up and down
   GM: Uh.. Okay - Roll some fate die and if you get a "+" it's in the right position
   Grindon The Brave: Cool - "4dFc"
   GNOLL: [2]
   GM: The gate shudders, but remains still
   Grindon The Brave: Ugh, I hate puzzles. I'll just hit it with my axe..
   GM: *Sigh*...
```

## Conditional Rolling

Some systems may get you to roll subsequent rolls on certain conditions. For example, if you roll a 1 on a d20, maybe your magic spell explodes, causing 1d6 damage to everyone around them. To express this we use conditions.

These follow a *ternary* syntax, which is to say:
> initial_roll_and_condition[do_if_condition_met|otherwise_do_this]
> d20#1[d6|p]

There are some key-letters which may be used:
 - **P** - Persist. Use the initial Roll again
 - **S** - Scrap. Remove the initial roll (if there is no other value mentioned, 0 will be the result value) 

