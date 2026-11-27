Value functions are strings that return a value depending on the game state and given parameters.

Returns a value `n1`. If given `condition` is met, returns `n2` instead.

```
<n1>
OR
<n1><function><n2>
```

Where:
- `<n1>` is the initial value. **Defaults to 0** if blank
- `<function>` is a value function, either conditional or arithmetic (see below)
- `<n2>` is the value to use based on the given conditional function. **Defaults to 1** if blank
	- Conditional - Returns `<n2>` if the conditional function is true
	- Arithmetic - Applies a math function between `<n1>` and `<n2>`
To perform nested value functions, either `n` value can be replaced with another value function inside of brackets `[ ]`

## Dynamic Number Values
The following can be used as `<n1>`  or `<n2>` in place of a constant `int` to return a dynamic value.

| Syntax                                | Returns                                               | Example                                              |
| ------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| `f(<filter>)`                         | Count of cards on <u>f</u>ield<br>with filter         | `f(FE)`<br>Number of Evolved Followers on field      |
| `x(<filter>)`                         | Count of cards in E<u>X</u> area with filter          | `x(KS)`<br>Number of spell tokens in EX area<br>     |
| `y(<filter>)`                         | Count of cards in cemeter<u>y</u> with filter         | `y(F)`<br>Number of Followers in cemetery            |
| `p(<filter>)`                         | Count of cards on o<u>p</u>ponent's field with filter | `p(A)`<br>Number of Amulets on opponent's field      |
| `z(<filter>)`                         | Count of cards in opponent's cemetery with filter     | `z(F)`<br>Number of Followers in opponent's cemetery |
| `C`                                   | <u>C</u>ombo (number of cards played this turn)       |                                                      |
| `H`                                   | Number of cards in <u>h</u>and                        |                                                      |
| `H(<filter>)`                         | Number of cards in <u>h</u>and with filter            | `H(F)`<br>Number of followers in hand                |
| `A`                                   | This card's <u>A</u>ttack                             |                                                      |
| `D`                                   | This card's <u>D</u>efense                            |                                                      |
| `P`                                   | This card's <u>P</u>lay Point Cost                    |                                                      |
| `r(<counterName>)`                    | Amount of specified counte<u>r</u> on this card       | `r(Stack)`<br>Number of Stack counters on this card  |
| `L`                                   | <u>L</u>eader's defense                               |                                                      |
| `#(<field>)`<br>`#(<field>,<filter>)` | Advanced values                                       | See below                                            |

### Advanced Values
The `#(<stat>)` number value is used to access advanced/infrequently used stats and info about players or cards. `<stat>` is the name of the stat to fetch, with an optional `<filter>` to apply to the given stat.

| Field Name                | Description                                                           | Has Filter | Notes                                                                                                                |
| ------------------------- | --------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------- |
| `attacked`                | Number of cards that have attacked this turn                          | ✅         |                                                                                                                      |
| `destroyed`               | Number of cards destroyed this turn                                   | ✅         |                                                                                                                      |
| `discarded`               | Number of cards discarded this turn                                   | ✅         |                                                                                                                      |
| `evolved`                 | Number of cards evolved this turn                                     | ✅         |                                                                                                                      |
| `evolveDeckFaceUp`        | Number of face up cards in the evolve deck                            | ✅         |                                                                                                                      |
| `leftField`               | Number of cards that have left the player's field this turn           | ✅         |                                                                                                                      |
| `returnedToHandFromField` | Number of cards returned to hand from the field this turn             | ✅         |                                                                                                                      |
| `spellsPlayed`            | Number of spells played this turn                                     | ✅         |                                                                                                                      |
| `evolveDeckFaceDown`      | Number of face down cards in the evolve deck                          | ❌         |                                                                                                                      |
| `playPoints`              | Player's current play points                                          | ❌         |                                                                                                                      |
| `maxPlayPoints`           | Player's current max play points                                      | ❌         |                                                                                                                      |
| `evolvePoints`            | Player's current evolve points                                        | ❌         |                                                                                                                      |
| `superEvolvePoints`       | Player's current super evolve points                                  | ❌         |                                                                                                                      |
| `turnNumber`              | Current player's turn number                                          | ❌         |                                                                                                                      |
| `turnsOnField`            | Number of turns this card has been on the field                       | ❌         | Count starts at 0 (cards placed this turn return `0` until next turn)<br>Cards that are not on the field return `-1` |
| `isOnFieldFromCemetery`   | 1 if thsi card was placed on the field from the cemetery, 0 otherwise | ❌         |                                                                                                                      |

Developer's Note: The advanced value function is the "miscellaneous" field, where things that are too infrequently used and/or complex to get their own single letter/function are.

---
## Conditional Functions
Conditional functions are case-sensitive. If the conditional function is met, returns `<n2>` instead of `<n1>`. If `<n2>` is not provided and the condition is met, `<n2>` defaults to a value of 1.

| Syntax | Function                  | Example                                                           |
| ------ | ------------------------- | ----------------------------------------------------------------- |
| `c(X)` | <u>C</u>ombo (X)          | `1c(3)4`<br>1, or if Combo (3), then 4                            |
| `s(X)` | <u>S</u>pellchain (X)     | `1s(3)4`<br>1, or if Spellchain (3), then 4                       |
| `o`    | <u>O</u>verflow           | `1o4`<br>1, or if Overflow is active, then 4                      |
| `n(X)` | <u>N</u>ecrocharge (X)    | `1n(10)4`<br>1, or if Necrocharge (10), then 4                    |
| `g`    | San<u>g</u>uine           | `1g4`<br>1, or if Sanguine is active, then 4                      |
| `t`    | Is <u>T</u>urn Player     | `0t1`<br>0, or if it is the player's turn, then 1                 |
| `~`    | Card Filter               | `1~(EF)5`<br>1, or if this card is an Evolved Follower, then 5    |
| `?`    | Conditional (IF Function) | `1?(f(F))4`<br>1, or if there is a Follower on your field, then 4 |

## Arithmetic Functions
Arithmetic functions apply math to both sides of the value formula to calculate the return value. Boolean functions, such as greater than or less than, return 1 if the comparison is true, and return 0 otherwise.

| Syntax | Function       | Example                                                                                 |
| ------ | -------------- | --------------------------------------------------------------------------------------- |
| `+`    | Addition       | `1+H`<br>1 + Number of cards in hand                                                    |
| `-`    | Subtraction    | `C-1`<br>Combo - 1                                                                      |
| `*`    | Multiplication | `H*2`<br>Number of cards in hand * 2                                                    |
| `/`    | Division       | Integer division                                                                        |
| `%`    | Modulus        |                                                                                         |
| `=`    | Equals         | `A=2`<br>If Attack is equal to 2, returns `1`, otherwise `0`                            |
| `>`    | Greater Than   | `A>3`<br>If Attack is greater than 3, returns `1`, otherwise `0`                        |
| `<`    | Less Than      | `D<3`<br>If Defense is less than 3, returns `1`, otherwise `0`                          |
| `\|`   | Boolean OR     | `[A>3] \| [D>3]`<br>If Attack or Defense is greater than 3, returns `1`, otherwise `0`  |
| `&`    | Boolean AND    | `[A>3] & [D>3]`<br>If Attack and Defense are greater than 3, returns `1`, otherwise `0` |
