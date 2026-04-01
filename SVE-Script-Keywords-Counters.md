# Keywords
The following game keywords are supported:
- Ward
- Storm
- Rush
- Assail
- Intimidate
- Drain
- Bane
- Aura
- Quick
- Stack
Currently, a card cannot have more than 1 instance of any given keyword, with the exception of `Stack`, as that is handled internally as a counter, which has different logic than normal keywords. 

## Effects as Keywords
The following are uSVE internal "keywords" used to handle certain passive effects:

| Keyword                                         | Description                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `IgnoreWard`                                    | This card ignores ward                                                                           |
| `PutOnFieldEngaged`                             | This card is put onto the field engaged                                                          |
| `CannotAttack`                                  | This card cannot attack                                                                          |
| `CannotAttackLeaders`                           | This card cannot attack leaders                                                                  |
| `CannotDealDamage`                              | This card cannot deal damage                                                                     |
| `UseDefAsAtk`                                   | This card deals damage equal to its defense instead of its attack                                |
| `DoesNotTakeCombatDamage`                       | This card does not take combat damage                                                            |
| `DoesNotTakeDamage`                             | This card does not take damage                                                                   |
| `CannotDestroyByAbilities`                      | This card cannot be destroyed by abilities (the `Destroy` effect)                                |
| `RuneFollowersForSpellchain`                    | While this card is on the field, Runecraft followers in your cemetery are counted for Spellchain |
| `Plus1Damage`<br>`Plus2Damage`<br>`Plus4Damage` | This follower deals X more combat damage<br>(separate from an attack stat buff)                  |
| `DamageReduction1`                              | This follower takes 1 less damage from combat                                                    |
| `DamageReductionAbilities1`                     | This follower takes 1 less damage from abilities                                                 |

# Counters
List of supported counter names:
- Stack
- Spell
- Prayer
