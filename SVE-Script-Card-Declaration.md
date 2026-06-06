Cards in a script file are declared with the following fields:

| Syntax                                                                | Description                                                                                    | Required                                 |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `name <name>;`                                                        | Card Name                                                                                      | ✅                                        |
| `id <ID>;`                                                            | Official Card ID                                                                               | ✅                                        |
| `id-en <ID>;`                                                         | Official Card ID in EN, if different from JP<br>(Excluding the "EN" at the end of the ID)      | ❌                                        |
| `class <class>;`                                                      | Deck Construction Class¹                                                                       | ✅                                        |
| `universe <universe>;`                                                | Deck Construction Universe                                                                     | ❌                                        |
| `type <type>;`                                                        | Card Type<br>`Follower`, `Evolved Follower`, `Spell`, `Evolved Spell`, `Amulet`, or `Leader`²  | ✅                                        |
| `trait <trait>;`                                                      | Card Trait(s), separated by backslashes (`<trait1> / <trait2>`)                                | ✅ (except Leaders)                       |
| `cost <cost>;`                                                        | Play Point Cost                                                                                | ✅ (except Evolved Cards and Leaders)     |
| `stats <atk>/<def>;`                                                  | Attack and Defense                                                                             | ✅ (only Followers and Evolved Followers) |
| `text "<text>";`                                                      | Card Text                                                                                      | ❌                                        |
| `evolve <cost>;`                                                      | Evolve Cost                                                                                    | ❌                                        |
| `serve;`<br>`serve2;`<br>`serve3;`                                    | \[Serve\]\[Cost X\] Race this follower X times<br>(X defaults to 1)                            | ❌                                        |
| `keyword <keyword>;`<br>or<br>`keywords <keyword1>, <keyword2>, ...;` | [Keywords][Keywords]<br>`keyword` and `keywords` (with/without `s`) are freely interchangeable | ❌                                        |
| `ability <parameters> {`<br>`  <effect parameters>`<br>`}`            | [Ability Definition][Abilities]                                                                | ❌                                        |

¹ Classes can omit the "craft" portion of their name (example: both `Forest` and `Forestcraft` are valid)
² Tokens should have `/ Token` included in their card type (example: `type Follower / Token;`)

Note that all lines, except ability declarations, end in a semicolon (`;`). Any invalid lines are ignored.

A card declaration must start with the card name. A card declaration does not end until a new card is declared (new card name), or until the end of the file.

[Abilities]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Abilities
[Keywords]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Keywords-Counters
