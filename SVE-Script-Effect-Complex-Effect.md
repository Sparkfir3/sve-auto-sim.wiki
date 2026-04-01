Complex Effect is an effect type that uses a (second) custom language to perform advanced effects, and also can be used to perform unique targeting and sequencing logic. The complex effect scripting is more similar to a traditional programming language than the regular SVE script, with variables and function(-esque) calls.

Line endings are marked by line breaks (no semicolons, I don't wanna fix the script parser). Indenting does not matter.

# Variables
Variables are created using the following syntax:
```
let <varName> = <value>
```
where `<value>` is a value-type object (other object types to be supported later).

(PLANNED) Arithmetic functions (`+`, `-`, `*`) on two values is supported: `<valueA> + <valueB>`

## Functions

| Name            | Arguments   | Return Type | Description                                                         |
| --------------- | ----------- | ----------- | ------------------------------------------------------------------- |
| `revealTopDeck` |             | Card        | Reveals the top card of player's deck, and returns that card        |
| `payCost()`     | Effect Name | Effect Cost | (WORK IN PROGRESS)<br>Pays the cost of the specified ability/effect |

## Object Types

### Value
Raw number value

### Card
Reference to a card object in the game

Functions & Properties:

| Function Name | Arguments                        | Return Type | Description                               |
| ------------- | -------------------------------- | ----------- | ----------------------------------------- |
| `getValue()`  | [Value Function][Value Function] | Value       | Resolves a value function using this card |

### Effect Cost
(WORK IN PROGRESS) Reference to the cost paid for an effect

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

Effects can be performed with overridden amounts, where the `amount` field on the target effect is overwritten with the value of a variable:
```
perform <effectName> { amount = <varName> }
```

---

# Examples
Reveal the top card of the player's deck, and perform the `Atk` effect using that card's play point cost.
```
let amt = revealTopDeck.getValue(P)
perform Atk { amount = amt }
```

[Value Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Value-Functions
