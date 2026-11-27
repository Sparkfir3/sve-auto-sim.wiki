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

Currently, a card cannot have more than 1 instance of any given keyword, with the exception of `Stack`, which is handled internally as a counter, and has different logic than normal keywords. 

## Effects as Keywords
The following are uSVE internal "keywords" used to handle certain passive effects:

| Keyword                                                          | Description                                                                                         |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `IgnoreWard`                                                     | This card ignores ward                                                                              |
| `PutOnFieldEngaged`                                              | This card is put onto the field engaged                                                             |
| `UseDefAsAtk`                                                    | This card deals damage equal to its defense instead of its attack                                   |
| `RuneFollowersForSpellchain`                                     | While this card is on the field, Runecraft followers in your cemetery are counted for Spellchain    |
| `CannotDestroyByAbilities`                                       | This card cannot be destroyed by abilities (the `Destroy` effect)                                   |
| `CannotAttack`                                                   | This card cannot attack                                                                             |
| `CannotAttackLeaders`                                            | This card cannot attack leaders                                                                     |
| `CannotAct`                                                      | This card cannot use acts (can still use Evolve)                                                    |
| `OpponentMustSelectAsTarget`                                     | Opponent must select this card as a target for effects if they can                                  |
| `CannotPlayFromEx`                                               | This card cannot be played from the EX area                                                         |
| `PlayerChooseAnyNumberOfOptions`                                 | If the player would choose 1 or more options, choose any number instead¹                            |
| `TriggerStartEndPhaseOnceMore`                                   | Abilities the player controls that trigger at the start of the end phase trigger an additional time |
| `Plus1Damage`<br>`Plus2Damage`<br>`Plus3Damage`<br>`Plus4Damage` | This follower deals X more combat damage<br>(separate from an attack stat buff)                     |
| `DamageReduction1`                                               | This follower takes 1 less damage from combat                                                       |
| `DamageReductionAbilities1`                                      | This follower takes 1 less damage from abilities                                                    |
| `DamageCap1`<br>`DamageCap2`<br>`DamageCap3`                     | If this card would take more than X damage, it takes X damage instead                               |
| `TakeReducedDamage1`                                             | This card takes 1 less damage                                                                       |
| `TakeIncreasedDamage1`                                           | This card takes 1 more damage                                                                       |
| `CannotDealDamage`                                               | This card cannot deal damage                                                                        |
| `DoesNotTakeDamage`                                              | This card does not take damage                                                                      |
| `DoesNotTakeCombatDamage`                                        | This card does not take combat damage                                                               |
| `DoubleCombatDamage`                                             | This card deals double combat damage                                                                |
| `DoubleLeaderDamage`                                             | This card deals double damage to leaders                                                            |
| `DoesNotTakeAbilityDamage`                                       | This card does not take damage from abilities                                                       |

¹ Only works from the EX area (at the time of writing, the only card with this effect is a Crest)

## Internal Keywords
Internal keywords are keywords that are automatically assigned to cards, either at compile-time or at runtime, based on their other properties or stats. They should not be manually assigned to cards in scripts.

| Keyword                          | Runtime<br>Only | Description                                                    |
| -------------------------------- | --------------- | -------------------------------------------------------------- |
| `EarthRite`                      | ❌               | This card has an ability with "Earth Rite"                     |
| `Evolve`                         | ❌               | This card has an Evolve ability                                |
| `IsRacing`                       | ✅               | This card is currently Racing                                  |
| `Serve1`<br>`Serve2`<br>`Serve3` | ❌               | This card has a Serve ability that races this follower X times |

---
# Counters
List of supported counter names (in order of set release/introduction/internal ID):
- Stack
- Spell
- Prayer
- Fable
- Soul
- Lightning
- Grace
- Calamity
- Mana
- Dormancy
- Seasonal
- DivineWater
- FightingSpirit
- Arrow
- Gigabyte
- Curse
- Fusion
- Pain
- Reversal
- Passion
- Bunclie
- Battery
