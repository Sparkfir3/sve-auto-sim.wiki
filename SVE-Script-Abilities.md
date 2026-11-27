Abilities are defined with the following syntax:

```
ability <trigger> { <ability parameters> }
OR
ability <trigger> name <name> { <ability parameters> }
```

The ability name is optional, and is primarily used internally to help differentiate abilities in scripts. However, it can also be used by certain effects (`Sequence` and `ChooseFromList`),
which reference abilities by internal name.

Surrounding the name in quotation marks is optional. If no name is provided, it defaults to the same text as the trigger. Abilities with the same trigger should be given different names.

Note that some effects are defined as special [keywords][Keywords] instead of abilities, such as "this card ignores Ward" being implemented as the `IgnoreWard` keyword.

---
# Triggers
An ability's trigger defines when it activates.

A note about spell cards and triggers: spell cards will execute their first ability listed with the `Spell` trigger, and will not trigger any other abilities automatically (use the `Sequence` effect to have a spell card perform multiple abilities/effects in a row).

Outside of being the first ability on a spell card, the `Spell` trigger is used to define abilities that do not trigger on their own, to be called by other abilities on that card (such as `Sequence` or `ChooseFromList`).

### Card Movement From Field

| Syntax                         | Uses Filter | Description                                                                  |
| ------------------------------ | ----------- | ---------------------------------------------------------------------------- |
| `Fanfare`                      | ❌           |                                                                              |
| `FanfareHand`                  | ❌           | When this card is placed on the stage from hand                              |
| `FanfareNotHand`               | ❌           | When this card is placed on the stage from any zone besides the hand         |
| `LastWords`                    | ❌           |                                                                              |
| `OnLeaveField`                 | ❌           | When this card leaves the field (to any zone)                                |
| `OnReturnToHandFromField`      | ❌           | When this card goes from the field to the player's hand                      |
| `OnOtherEnterField`            | ✅           | When a card (that is not this card) enters this player's field               |
| `OnOtherLeaveField`            | ✅           | When a card (that is not this card) leaves this player's field               |
| `OnOtherFieldToCemetery`       | ✅           | When a card (that is not this card) goes from the field to the cemetery      |
| `OnOtherReturnToHandFromField` | ✅           | When a card (that is not this card) goes from the field to the player's hand |
| `OnOpponentCardEnterField`     | ✅           | When an opponent's card enters that player's field                           |
| `OnOpponentCardLeaveField`     | ✅           | When an opponent's card leaves that player's field                           |
| `OnOpponentCardDestroyed`      | ✅           | When an opponent's card is destroyed                                         |

### Card Movement (Other)

| Syntax        | Uses Filter | Description                                    |
| ------------- | ----------- | ---------------------------------------------- |
| `OnDiscarded` | ❌          | When this card is discarded (hand to cemetery) |

### Card/Player Actions

| Syntax               | Uses Filter | Description                                           |
| -------------------- | ----------- | ----------------------------------------------------- |
| `OnEvolve`           | ❌          |                                                       |
| `OnSuperEvolve`      | ❌          |                                                       |
| `OnRace`             | ❌          |                                                       |
| `OnOtherEvolve`      | ✅          | When another card on the player's field evolves       |
| `OnOtherSuperEvolve` | ✅          | When another card on the player's field super evolves |
| `OnOtherRace`        | ✅          | When another card on the player's field races         |
| `OnPlaySpell`        | ✅          |                                                       |

### Combat

| Syntax               | Uses Filter | Description                                                       |
| -------------------- | ----------- | ----------------------------------------------------------------- |
| `Strike`             | ✅          | See Footnote¹                                                     |
| `FollowerStrike`     | ✅          | See Footnote¹                                                     |
| `LeaderStrike`       | ❌          |                                                                   |
| `OnDealCombatDamage` | ❌          |                                                                   |
| `OnOtherAttack`      | ✅          | When a card (that is not this card) on the player's field attacks |

¹ Effect target mode `TriggerCard` is supported if attacking a follower, with the trigger card being the attack target.

### Game Phases & Other

| Syntax                     | Uses Filter | Description                                               |
| -------------------------- | ----------- | --------------------------------------------------------- |
| `StartMainPhase`           | ❌           | Start of your main phase                                  |
| `StartMainPhaseFromExArea` | ❌           | Start of your main phase (if this card is in the EX area) |
| `StartOpponentMainPhase`   | ❌           | Start of your opponent's main phase                       |
| `StartEndPhase`            | ❌           | Start of your end phase                                   |
| `StartEndPhaseFromExArea`  | ❌           | Start of your end phase (if this card is in the EX area)  |
| `OnLeaderGainDefense`      | ❌           |                                                           |
| `OnSelectedForAbility`     | ❌           | When this card is targeted for an ability                 |

### Non-Standard Triggers

| Syntax             | Uses Filter | Description                                                                                                                                                           |
| ------------------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Act` / `Activate` | ❌          | Activated Ability                                                                                                                                                     |
| `ModifiedCost`     | ❌          | Defines an alternate or reduced cost that can be used to play this card<br>Has a unique effect list and functionality                                                 |
| `Spell`            | ❌          | Not triggered automatically. Used for spells and sequencing effects<br>**NOTE:** Spell cards *always* start with the first ability in the list, regardless of trigger |
| `Passive`          | ✅          | Passive Ability, which is always active while this card is on the field<br>Has a unique effect list and functionality                                                 |

---
# Ability Parameters

| Syntax                        | Description                                                                                                                     | Notes                                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `effect <effect type>;`       | [Effect Definition](#effect-definitions)                                                                                        |                                                                                                                                                      |
| `cost (cost1), (cost2), ...;` | [Ability Costs][Ability Cost]                                                                                                   |                                                                                                                                                      |
| `text <text>;`                | Effect Text<br>(Quotation marks optional)                                                                                       | Displayed when:<br>- Performing any effect that has user interaction (targeting, check top deck, etc.)<br>- In the menu for selecting an Act ability |
| `condition <condition>;`¹     | Condition that must be met in order to perform the effect. If not met, the effect is skipped/can't be performed.¹<br>           | `<condition>` is a [value function][Value Function] that is true if the returned number is greater than 0.                                           |
| `filter <filter>;`            | [Filter Function][Filter Function]<br>Used by specific effect triggers to filter which cards can cause this ability to trigger. | Only supported by specific triggers (see [list of triggers](#triggers))                                                                              |

¹ By default, the condition check is performed when the ability is executed (or is attempted to be executed). To have this condition check be performed when the ability is triggered instead (preventing it from being added to the confirmation timing effect pool), prepend the condition with `<<` (bit shift left).

All parameter lines must end in a semicolon (`;`).

---
# Effect Definitions
Effect definitions have the following syntax:

```
effect <effect name>(<args>);
OR
effect <effect name>(<args>) to <target> <filter>;
```

- `<effect name>` is the [type of effect][Effect List] to perform
- `<args>` is the list of arguments for the effect type, specific to each effect
- The `to` keyword should only be included if a `target` or `filter` is provided
- `<target>` is the target of the effect. Some effects do not use a target, or are limited to specific targets
    - If no target is specified, the default target is `Self`
- `<filter>` is a [filter function][Filter Function] that controls which cards can be targeted, when applicable
    - A filter can only be used if a target is provided
    - If no filter is provided, it defaults to a blank filter (allows for any card to be targeted)
    - For passive abilities, the filter can be provided as an ability parameter (it's own line) or as a target modifier

## List of Effect Targets
Unless specified otherwise, all target modes only target cards on the field by default

| Target Name                  | Notes                                                                                                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Self`                       | Usually the card performing the effect (on the field)<br>For some effects (such as `DrawCard`), targets corresponding player<br>Ignores any filter, if provided |
| `SelfFromHand`               | The card performing the effect in hand<br>Used for `ActFromHand`                                                                                                |
| `SelfFromEx`                 | The card performing the effect in the EX area<br>Used for `ActFromExArea`                                                                                       |
| `Leader`                     | Owner player's leader                                                                                                                                           |
| `AllPlayerCards`             | All cards on owner player's field                                                                                                                               |
| `AllPlayerCardsEx`           | All cards in owner player's EX area                                                                                                                             |
| `AllPlayerCardsFieldAndEx`   | All cards on owner player's field and EX area                                                                                                                   |
| `AllPlayerCardsAndLeader`    | All cards on owner player's field and player's leader                                                                                                           |
| `TargetPlayerCard`           | Target card(s) on owner player's field                                                                                                                          |
| `TargetPlayerCardEx`         | Target card(s) in owner player's EX area                                                                                                                        |
| `TargetPlayerCardFieldOrEx`  | Target card(s) on owner player's field or EX area                                                                                                               |
| `TargetPlayerCardOrLeader`   | ⚠️ Not implemented ⚠️                                                                                                                                           |
| `Opponent`                   |                                                                                                                                                                 |
| `OpponentLeader`             |                                                                                                                                                                 |
| `AllOpponentCards`           | All cards on opponent's field                                                                                                                                   |
| `AllOpponentCardsEx`         | All cards on opponent's player's EX area                                                                                                                        |
| `AllOpponentCardsFieldAndEx` | All cards on opponent's field and EX area                                                                                                                       |
| `TargetOpponentCard`         | Target card(s) on opponent player's field                                                                                                                       |
| `TargetOpponentCardOrLeader` | Target card(s) on opponent player's field, or opponent leader<br>Filters do not affect being able to target a leader                                            |
| `TargetOpponentCardEx`       | Target card(s) on opponent player's EX area                                                                                                                     |
| `AllCards`                   | All cards on both player's fields                                                                                                                               |
| `TargetCard`                 | Target card(s) on either/both player's fields                                                                                                                   |
| `AllPlayers`                 |                                                                                                                                                                 |
| `AllLeaders`                 |                                                                                                                                                                 |
| `TriggerCard`                | Card that triggered this effect<br>Used by the `OnOther` family of ability triggers                                                                             |
| `MultiTargetMode`            | Advanced targeting using multiple target-filter pairs at once<br>Detailed write-up coming soon (tm)                                                             |

---
# A "Flow Chart" Analogy
A good way to view abilities (and how some effects interact with them) is to view each ability as a flow chart node, or a code function.

An ability's trigger defines when/how that ability is called:
- `Passive`-type abilities are always active
- All other triggers, except `Spell`, are called during their specific timing
- `Spell` trigger abilities are called:
	- If on a spell card, when that spell is played (only if this ability/node is the first one in the list)
	- If another ability (another flow chart node) calls it

The other properties of the ability can be viewed as:
- `name` - the function name
- `effect` - the primary content/functionality of the ability
- `cost` - the cost needed to execute this ability
- `condition` - an `if !<condition> then return;` statement before the effect
- `filter` - modifies the ability trigger

While most nodes on our theoretical-flow-chart will be floating/not connected to anything, some effects will form connections or paths between nodes. For example:
- The `Sequence` effect will call the given list of nodes/functions in order
- The `[Action]AndTarget` style of effects call the given list of nodes in order, but modifies the properties of those nodes before calling them
	- With these effects, the called node's effect's `filter` field (if it has one) is modified, appending a special filter function that only filters for the relevant cards
		- This targets the `filter` field in the *effect*, and NOT on the ability/trigger
- The `PerformAsEachTarget` effect takes a different card and has it call a copy of this card's ability

[Ability Cost]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Costs
[Effect List]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Effect-List
[Filter Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Filter-Functions
[Keywords]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Keywords-Counters
[Value Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Value-Functions
