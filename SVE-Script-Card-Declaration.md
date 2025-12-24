Cards in a script file are declared with the following fields:

| Syntax                                                                | Description                                                                                                                             | Required                                 |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `name <name>;`                                                        | Card Name                                                                                                                               | ✅                                        |
| `id <ID>;`                                                            | Official Card ID                                                                                                                        | ✅                                        |
| `class <class>;`                                                      | Deck Construction Class                                                                                                                 | ✅                                        |
| `universe <universe>;`                                                | Deck Construction Universe                                                                                                              | ❌                                        |
| `type <type>;`                                                        | Card Type<br>`Follower`, `Evolved Follower`, `Spell`, `Amulet`, or `Leader`<br>Tokens should have `/ Token` included in their card type | ✅                                        |
| `trait <trait>;`                                                      | Card Trait(s), separated by backslashes (`<trait1> / <trait2>`)                                                                         | ✅ (except Leaders)                       |
| `cost <cost>;`                                                        | Play Point Cost                                                                                                                         | ✅ (except Evolved Followers and Leaders) |
| `stats <atk>/<def>;`                                                  | Attack and Defense                                                                                                                      | ✅ (only Followers and Evolved Followers) |
| `text "<text>";`                                                      | Card Text                                                                                                                               | ❌                                        |
| `evolve <cost>;`                                                      | Evolve Cost                                                                                                                             | ❌                                        |
| `keyword <keyword>;`<br>or<br>`keywords <keyword1>, <keyword2>, ...;` | [Keywords][Keywords]<br>`keyword` and `keywords` (with/without `s`) are freely interchangeable                                          | ❌                                        |
| `ability <parameters> {`<br>`  <effect parameters>`<br>`}`            | [Ability Definition][Abilities]                                                                                                         | ❌                                        |

Note that all lines, except ability declarations, end in a semicolon (`;`). Any invalid lines are ignored.

A card declaration must start with the card name. A card declaration does not end until a new card is declared (new card name), or until the end of the file.

[Abilities]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Abilities
[Keywords]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Keywords-Counters
