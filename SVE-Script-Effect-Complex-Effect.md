Complex Effect is an effect type that uses a (second) custom language to perform advanced effects, and is used to perform unique targeting and sequencing logic. Complex effect scripting vaguely resembles OOP, with variables and function calls.

Line endings are marked by line breaks (no semicolons, they break the script parser and updating it is not worth the effort). Indenting does not matter.

---
# Variables
Variables are created and assigned using the following syntax:
```
let <varName> = <value>
```
where `<value>` is a value-type object, which can be obtained from a function call, or can be a raw value function.

Existing complex effect variables can be used in assignments. If `<value>` is not a complex effect function, it is treated a raw value function, and all instances of existing variable names are replaced with their corresponding value (see [examples](#examples)).

Function calls cannot be nested inside value functions. To use arithmetic (`+`, `-`, `*`, etc.) with functions or existing variables, perform the function call first, then perform the arithmetic as a value function on a separate line.
```
# INVALID
let x = revealTopDeck.getValue(A) + 1

# VALID
let x = revealTopDeck.getValue(A)
let x = x + 1
```

## Function List

| Name            | Arguments   | Return Type | Description                                                                                                                           |
| --------------- | ----------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `revealTopDeck` |             | Card        | Reveals the top card of player's deck, and returns that card                                                                          |
| `payCost()`¹    | Effect Name | Effect Cost | Pays the cost of the specified ability/effect<br>The player can decline paying the cost. If so, the entire complex effect is canceled |

¹ The cost to pay should be attached to an ability other than the complex effect. If attached to the complex effect, the cost will be paid before resolving the effect, and the complex effect function will not have access to the data from that cost. Intended to be paired with `performCostless`.

---
## Object Types

### Value
A raw [value function][Value Function]

### Card
Reference to a card object in the game

Functions & Properties:

| Function Name | Arguments                        | Return Type | Description                                                 |
| ------------- | -------------------------------- | ----------- | ----------------------------------------------------------- |
| `getValue()`  | [Value Function][Value Function] | Value       | Resolves a [value function][Value Function] using this card |

### Effect Cost
Reference to the cost paid for an effect

Functions & Properties:

| Name              | Arguments | Return Type | Description                                                |
| ----------------- | --------- | ----------- | ---------------------------------------------------------- |
| `movedCardsCount` |           | Value       | The amount of cards moved (to/from any zone) for this cost |

---

# Effect Execution
To perform an effect, use the syntax:
```
perform <effectName>
```
where `<effectName>` is the name of a different ability on this card. This performs the specified effect similarly to Sequence and similar effects.

To perform effects while ignoring their `cost` field, use `performCostless` instead:
```
performCostless <effectName>
```

Effects can be performed with overridden amounts, where the `amount` field on the target effect is overwritten with the value of a variable:
```
perform <effectName> { amount = <varName> }
```

---

# Examples
Reveal the top card of your deck. Give this follower Atk+X. X equals the revealed card's defense.
```
ability Spell name Complex {
	effect ComplexEffect (
		let amt = revealTopDeck.getValue(D)
		perform Atk { amount = amt }
	);
}
ability Spell name Atk {
    effect GiveStat(Atk, _) to Self;
}
```

Return any number of other followers on your field to their owners' hands: Deal X damage to each enemy follower on the field. X equals 2 times the number of cards returned.
```
ability Spell name Complex {
    effect ComplexEffect(
        let amt = payCost(Damage).movedCardsCount
        let amt = amt * 2
        performCostless Damage { amount = amt }
    );
}
ability Spell name Damage {
    cost (ReturnToHand, TargetPlayerCard, FXm(0,5));
    effect DealDamage(_) to AllOpponentCards F;
}
```

[Value Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Value-Functions
