Filter functions are strings used to filter effect targets. A blank filter function matches all cards. Filter functions are case-sensitive

| Syntax                                     | Filter                 | Notes                                                                                                                                                                                                                                 |
| ------------------------------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `F`                                        | <u>F</u>ollower        |                                                                                                                                                                                                                                       |
| `S`                                        | <u>S</u>pell           |                                                                                                                                                                                                                                       |
| `A`                                        | <u>A</u>mulet          |                                                                                                                                                                                                                                       |
| `E`                                        | <u>E</u>volved         |                                                                                                                                                                                                                                       |
| `V`                                        | Ad<u>v</u>anced        |                                                                                                                                                                                                                                       |
| `K`                                        | To<u>k</u>en           |                                                                                                                                                                                                                                       |
| `T`                                        | Cres<u>t</u>           |                                                                                                                                                                                                                                       |
| `R`                                        | <u>R</u>eserved        | Untapped. All cards not on the field are considered reserved                                                                                                                                                                          |
| `N`                                        | E<u>n</u>gaged         | Tapped. All cards not on the field are considered not engaged                                                                                                                                                                         |
| `C`                                        | Ra<u>c</u>ing          |                                                                                                                                                                                                                                       |
| `a(<amount>)`                              | <u>A</u>ttack          | Supports min/max amount `a(m(<min>,<max>))`                                                                                                                                                                                           |
| `d(<amount>)`                              | <u>D</u>efense         | Supports min/max amount `d(m(<min>,<max>))`                                                                                                                                                                                           |
| `e(<amount>)`                              | <u>E</u>volve Cost     | All cards that can't evolve have an evolve cost of -1<br>Supports min/max amount `e(m(<min>,<max>))`                                                                                                                                  |
| `p(<amount>)`                              | <u>P</u>lay Point Cost | Supports min/max amount `p(m(<min>,<max>))`                                                                                                                                                                                           |
| `X`                                        | E<u>x</u>clude Self    | Excludes the card that the effect is originating from                                                                                                                                                                                 |
| `t(<trait>)`<br>`t(<trait1>,<trait2>,...)` | <u>T</u>rait           | Cards with at least 1 of the given trait(s) (case-sensitive)<br>Example: `t(Pixie)` checks for "Pixie" trait                                                                                                                          |
| `k(<keyword>)`                             | <u>K</u>eyword         | Cards with given keyword (case-sensitive)<br>Example: `k(Ward)` checks for cards with Ward                                                                                                                                            |
| `r(<counter>,`<br>`<amount>)`              | Counte<u>r</u>         | Cards with at least given amount of counter (case-sensitive)<br>If no amount is specified, defaults to 1<br>Example: `r(Stack)` checks for cards with a Stack counter<br>Example: `r(Spell,3)` checks for cards with 3 Spell counters |
| `c(<class>)`                               | Class                  | "-craft" suffix is optional                                                                                                                                                                                                           |
| `n(<name>)`                                | Card <u>N</u>ame       | Cards with given name (exact match, case-sensitive)                                                                                                                                                                                   |
| `nE(<name>)`                               | Name Contains          | Cards whose name contains the given string                                                                                                                                                                                            |
| `#(<field>)`                               | Advanced Filter        | See Advanced Filters section below                                                                                                                                                                                                    |
| `i(<int>[])`                               | Instance IDs           | ⚠️ FOR INTERNAL/BACKEND USE ONLY<br>Filters for cards with given instance IDs                                                                                                                                                         |

## Special Parameters:

| Syntax           | Filter                       | Notes                                                                                                           |
| ---------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `m(<min>,<max>)` | Min/Max                      | Specifies a specific minimum and maximum amount of cards that can be targeted.<br>Default is a min and max of 1 |
| `!`              | Inverse                      | Applies an inverse/NOT check to the next filter entry<br>Example: `F!E` = Non-evolved Followers                 |
| `\|(<filter>)`   | Filter OR                    | Define a second filter formula that can be passed instead of the main one                                       |
| `n^`             | Name Exclusive OR            | Selected cards must have different names from each other¹                                                       |
| `p^`             | Play Point Cost Exclusive OR | Selected cards must have different base costs from each other¹                                                  |
| `pE(<amount>)`   | Play Point Sum Total         | Selected cards must have a total cost of X or lower¹                                                            |

¹ Currently only supported by effects that select cards from the deck, cemetery, or evolve deck, or for value formulas that count cards in a zone by filter. Does not work with special parameter `Filter OR`.

---
# Advanced Filters
The `#(<field>)` filter is used to access advanced/infrequently used information about cards.

Using multiple advanced filters at once is not currently supported.

| Field                    | Description                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `hasEvolveDeckTarget`    | If the card has a corresponding face-down card in the evolve deck                                           |
| `turnsOnField, <amount>` | Number of turns the card has been on the field<br>Supports min/max amount `#(turnsOnField, m(<min>,<max>))` |

Developer's Note: The advanced filter is the "miscellaneous" field, where things that are too infrequently used to get their own letter/function are put.

---
# Shortcut Filters
Shortcuts can be used as shorthand for commonly used filters. All shortcuts start with a `#` symbol.

Internally, these are replaced with it's corresponding value, as if the full filter was typed out, and *does not* have unique logic for handling. Because of this, shortcuts do not support inverse filters `!`.

| Shortcut | Value       | Notes                  |
| -------- | ----------- | ---------------------- |
| `#F`     | `F!k(Aura)` | Followers without Aura |
| `#a`     | `!k(Aura)`  | Card without Aura      |
| `#e`     | `k(Evolve)` | Card with Evolve       |

---
# Notes
All effects that select a target automatically ignore cards with Aura on the opponent's field, so Aura does not need to be specified for in lines such as `TargetOpponentCard F`. However, Aura does need to be checked for in other items such as `condition` lines or other scenarios where a filter is used outside of a target modifier.
