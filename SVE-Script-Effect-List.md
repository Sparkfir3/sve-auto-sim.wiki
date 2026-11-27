# Triggered Effect List

## Card Movement Effects
Effects that handle moving a card from one zone to another

### Deck to Zone

| Name                    | Args                                                | Target | Filter | Description                                                                                                              |
| ----------------------- | --------------------------------------------------- | ------ | ------ | ------------------------------------------------------------------------------------------------------------------------ |
| `DeckToField`           |                                                     | ✅     | ❌     | Send target card from deck to field. Only for use with `ComplexEffect`                                                   |
| `Draw` / `DrawCard`     | `amount`                                            | ✅     | ❌     | Target player draws X cards                                                                                              |
| `Mill`                  | `amount`                                            | ❌     | ❌     | Send X cards from top deck to cemetery                                                                                   |
| `RedrawHand`            | `amount`                                            | ❌     | ❌     | Send all cards in hand to deck, shuffle, then draw X cards                                                               |
| `Search`                | `amount`, `filter`, `searchAction`¹                 | ❌     | ❌²    | Search X cards from deck, and send them to specified zone                                                                |
| `SearchFilteredOptions` | `amount`, `filteredSearchAction[]`                  | ❌     | ❌     | Search X cards from deck, and choose an action based on which filter it matches³                                         |
| `SearchMultiFilter`     | `searchAction`, `amountFilterPair[]`                | ❌     | ❌     | Search X cards corresponding to each filter, and send them to specified zone                                             |
| `SearchAndTarget`       | `amount`, `filter`, `searchAction`¹, `effectName[]` | ❌     | ❌²    | Search X cards from deck, and send them to specified zone, then perform the given effects on target card (if applicable) |
| `TopDeckToEx`           | `amount`                                            | ❌     | ❌     | Send top card of player's deck to the EX area                                                                            |
| `TopDeckToExAndTarget`  | `amount`, `effectName[]`                            | ❌     | ❌     | Send top card of player's deck to the EX area and perform given effects as `Sequence`                                    |

¹ The min/max target amount should be included in the `amount` and not the `filter`

² `filter` is still used, but as an effect arg instead of a target modifier, meaning it is included in the effect parentheses and not after the `to` keyword

³ Example for `SearchFilteredOptions`:

```
# Search your deck for a Beast follower, reveal it, and add it to your hand. If it costs 2 play points or less, you may put it onto your field instead.

effect SearchFilteredOptions(1, Ft(Beast), Hand, Ft(Beast)p(2), Field);
```

³ `SearchMultiFilter` is the search deck equivalent of effect targeting mode `MultiTargetMode`. Only supports up to three amount/filter pairs. Example syntax:

```
# Search your deck for a follower with "Orchis" in its name and a follower with "Zwei" in its name, and summon them.

effect SearchMultiFilter(Field, 1, nE(Orchis), 1, nE(Zwei));
```

See also:
- [Check Top Deck](#check-top-deck) effect

### Field/EX Area to Zone

| Name                    | Args           | Target | Filter | Description                                                                           |
| ----------------------- | -------------- | ------ | ------ | ------------------------------------------------------------------------------------- |
| `Banish`                |                | ✅     | ✅     | Banishes target card                                                                  |
| `BottomDeck`            |                | ✅     | ✅     | Returns target card to bottom of owner's deck                                         |
| `Destroy`               |                | ✅     | ✅     | Destroys target card (send to cemetery)                                               |
| `PutExToFieldAndTarget` | `effectName[]` | ✅     | ✅     | Send target card from EX area to field, then perform the given effects on target card |
| `ReturnToHand`          |                | ✅     | ✅     | Returns target card to owner's hand                                                   |
| `SendToCemetery`        |                | ✅     | ✅     | Sends target card to cemetery (but not marked destroyed)                              |
| `SendToExArea`          |                | ✅     | ✅     | Send target card to EX area                                                           |
| `TopDeck`               |                | ✅     | ✅     | Returns target card to top of owner's deck                                            |
| `TopOrBottomDeck`       |                | ✅     | ✅     | Player chooses to put target card to the top or bottom of it's owner's deck           |

See also:
- `DestroyAndControllerPerformEffect` under the [effect execution](#effect-execution) list

### Hand to Zone Movement

| Name                      | Args                                | Target | Filter | Description                                                                            |
| ------------------------- | ----------------------------------- | ------ | ------ | -------------------------------------------------------------------------------------- |
| `DiscardHand`             |                                     | ✅     | ❌     | Discard entire target player's hand                                                    |
| `DiscardRandomCard`       | `amount`                            | ✅     | ❌     | Discard a random card(s) from target player's hand                                     |
| `Discard`                 | `amount`, `filter`¹                 | ❌     | ❌²    | Discard specified amount of cards from hand (to cemetery)<br>Filter may be omitted     |
| `DiscardFromOpponentHand` | `amount`                            | ❌     | ❌     | View the opponent's hand and discard specified amount of cards from their hand         |
| `DiscardToBottomDeck`     | `amount`, `filter`¹                 | ❌     | ❌²    | Discard specified amount of cards from hand to bottom of deck<br>Filter may be omitted |
| `HandToExArea`            | `amount`, `filter`¹                 | ❌     | ❌²    | Place selected cards from hand into EX area<br>Filter may be omitted                   |
| `HandToExAreaAndTarget`   | `amount`, `filter`¹, `effectList[]` | ❌     | ❌²    | Perform `HandToExArea`, then perform the given effects on target card(s)               |
| `HandToField`             | `amount`, `filter`¹                 | ❌     | ❌²    | Place selected cards from hand onto field, ignoring costs<br>Filter may be omitted     |
| `HandToFieldAndTarget`    | `amount`, `filter`, `effectName[]`  | ❌     | ❌     | Perform `HandToField`, then perform the given effects on target card(s)                |

¹ The min/max target amount should be included in the `amount` and not the `filter`

² `filter` is still used, but as an effect arg instead of a target modifier, meaning it is included in the effect parentheses and not after the `to` keyword

### Cemetery to Zone Movement

| Name                           | Args                               | Target | Filter | Description                                                                                        |
| ------------------------------ | ---------------------------------- | ------ | ------ | -------------------------------------------------------------------------------------------------- |
| `CemeteryToDeckAndShuffle`     | `amount`, `filter`                 | ❌³    | ❌     | Return X cards from cemetery to player's deck and shuffle                                          |
| `CemeteryToExArea`             | `amount`, `filter`                 | ❌³    | ❌     | Place X cards from cemetery onto EX area                                                           |
| `CemeteryToExAreaAndTarget`    | `amount`, `filter`, `effectName[]` | ❌³    | ❌     | Perform `CemeteryToExArea`, then perform the given effects on target card(s)                       |
| `CemeteryToField`              | `amount`, `filter`¹                | ❌³    | ❌²    | Place X cards from cemetery onto the field                                                         |
| `CemeteryToFieldAndTarget`     | `amount`, `filter`, `effectName[]` | ❌³    | ❌     | Perform `CemeteryToField`, then perform the given effects on target card(s)                        |
| `CemeteryToFieldNoFanfare`     | `amount`, `filter`¹                | ❌³    | ❌²    | Perform `CemeteryToField` without triggering Fanfare                                               |
| `PlayCardFromCemeterySetCost`  | `filter`, `amount`                 | ❌     | ❌     | Play target card (of any type) from cemetery, ignoring its cost and using the given amount instead |
| `PlaySpellFromCemetery`        | `filter`                           | ❌     | ❌     | Play target spell from cemetery, using its cost                                                    |
| `PlaySpellFromCemeterySetCost` | `filter`, `amount`                 | ❌     | ❌     | Play target spell from cemetery, ignoring its cost and using the given amount instead              |
| `Salvage`                      | `amount`, `filter`¹                | ❌     | ❌²    | Add X cards from cemetery to hand                                                                  |

¹ The min/max target amount should be included in the `amount` and not the `filter`

² `filter` is still used, but as an effect arg instead of a target modifier, meaning it is included in the effect parentheses and not after the `to` keyword

³ Has alternate mode for target mode `TriggerCard` with no arguments, performing the effect on the card that triggered this effect (usually for "this card" when activating from Last Words)

### Evolve Deck to Zone Movement

| Name                   | Args               | Target | Filter | Description |
| ---------------------- | ------------------ | ------ | ------ | ----------- |
| `SummonFromEvolveDeck` | `filter`, `amount` | ❌     | ❌     |             |

¹ The min/max target amount should be included in the `amount` and not the `filter`

² `filter` is still used, but as an effect arg instead of a target modifier, meaning it is included in the effect parentheses and not after the `to` keyword

## Stat Effects
Effects that handle card stats, such as attack and defense. This includes a card's engaged/reserved (tapped/untapped) status.

| Name                         | Args                                     | Target | Filter | Description                                                              |
| ---------------------------- | ---------------------------------------- | ------ | ------ | ------------------------------------------------------------------------ |
| `DealDamage`                 | `amount`                                 | ✅     | ✅     | Deals X damage to card or leader                                         |
| `DrawThenDamage`             | `amount` (to draw), `amount` (to damage) | ✅     | ✅     | Target a card, draw a card, and then deal damage to targeted card        |
| `EngageCard`                 |                                          | ✅     | ✅     | Engages (taps) target card                                               |
| `GiveStat`                   | `stat`, `amount`                         | ✅     | ✅     | Gives X stat increase to target card or leader                           |
| `GiveStat`                   | `AtkDef`, `amount`, `amount`             | ✅     | ✅     | Mode of `GiveStat` for `AtkDef` to give separate `Atk` and `Def` amounts |
| `GiveStatEndOfTurn`          | `stat`, `amount`                         | ✅²    | ✅     | Gives X stat increase to target card until end of turn                   |
| `ReserveCard` /<br>`Refresh` |                                          | ✅     | ✅     | Reserves (untaps) target card                                            |
| `ResetStat`                  | `stat`                                   | ✅     | ✅     | Resets target card's specified stat                                      |
| `SetStat`                    | `stat`, `amount`                         | ✅     | ✅     | Directly sets X stat to Y                                                |
| `SetStatEndOfTurn`           | `stat`, `amount`                         | ✅     | ✅     | Directly sets X stat to Y until end of turn³                             |
| `DealDamageDivided`          | `amount`                                 | ❌     | ✅¹    | Deals X damage between specified number of target cards                  |

¹ Explicit number of targets as a min/max in the `filter` is required

² Does not support targeting leaders

³ Currently only supports the `Cost` stat

## Keyword Effects
Effects that handle card keywords

| Name                       | Args      | Target | Filter | Description                                                                 |
| -------------------------- | --------- | ------ | ------ | --------------------------------------------------------------------------- |
| `GiveKeyword`              | `keyword` | ✅     | ✅     | Gives X keyword to card                                                     |
| `GiveKeywordEndOfTurn`     | `keyword` | ✅     | ✅     | Gives X keyword to card until end of turn                                   |
| `GiveKeywordEndOfNextTurn` | `keyword` | ✅     | ✅     | Gives X keyword to card until end of the next turn (opposing player's turn) |

## Counter Effects
Effects that handle counters

| Name            | Args                | Target | Filter | Description                                                                                   |
| --------------- | ------------------- | ------ | ------ | --------------------------------------------------------------------------------------------- |
| `GiveCounter`   | `counter`, `amount` | ✅     | ✅     | Give X number of Y counters to card                                                           |
| `MoveCounters`  | `counter`, `amount` | ✅¹    | ✅     | Move X counters from this card to target card<br>If `amount` is not given, moves all counters |
| `RemoveCounter` | `counter`, `amount` | ✅     | ✅     | Remove X number of Y counters to card<br>If `amount` is not given, removes all counters       |

¹ Only supports target mode `TargetPlayerCard`, and any min/max target count in the filter will be ignored

## Token Effects
Effects that handle creating tokens

| Name                   | Args                                                 | Target | Filter | Description                                                                                           |
| ---------------------- | ---------------------------------------------------- | ------ | ------ | ----------------------------------------------------------------------------------------------------- |
| `Transform`            | `tokenName`                                          | ✅     | ✅     | Transform target card into specified token                                                            |
| `SummonToken`          | `tokenName`, `tokenOption`, `amount`                 | ❌     | ❌     | Summon token(s) with given arguments                                                                  |
| `SummonTokenAndTarget` | `tokenName`, `tokenOption`, `amount`, `effectName[]` | ❌     | ❌     | Summon token(s) with given arguments, then perform the given effects on the summoned tokens in order¹ |

¹ The effects are performed as normal, with the `filter` of the effect updated to only accept the summoned tokens. For example:
- `AllPlayerCards` will target all tokens (on the field) that were summoned by this effect
- `TargetPlayerCard` has the player choose a target(s) only from the summoned tokens (on the field)

## Sequencing Effects
Effects that handle unique effect sequencing execution, such as performing multiple effects in order or choosing from a list

### Ordered Sequence

| Name                                | Args                     | Target | Filter | Description                                                                                                                                   |
| ----------------------------------- | ------------------------ | ------ | ------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `DestroyAndControllerPerformEffect` | `effectName[]`           | ✅     | ✅     | Destroy target card, and the controller of that card performs the given effects as `Sequence`                                                 |
| `OpponentPerformEffect`             | `effectName`             | ✅     | ✅     | Opponent performs the given effect                                                                                                            |
| `PerformAsEachTarget`               | `effectName`             | ✅     | ✅     | Perform the given effect once for each target card, maintaining the effect's target mode and filter                                           |
| `OrderedTargetForSequence`          | `effectName[]`           | ✅¹    | ✅     | Select target cards in order, then perform effects as `Sequence` with filters limited to the targeted cards                                   |
| `PerformWithTargetAmount`           | `amount`, `effectName[]` | ✅     | ✅     | Select target card, use that card to calculate `amount`, then perform effects as `Sequence`, overriding any `amount` field with the new value |
| `TargetForSequence`                 | `effectName[]`           | ✅¹    | ✅     | Select target cards, then perform effects as `Sequence` with filters limited to targeted cards                                                |
| `TargetForSequenceWithTargetAmount` | `effectName[]`           | ✅¹    | ✅     | Combination of `TargetForSequence` and `PerformWithTargetAmount`                                                                              |
| `Sequence`                          | `effectName[]`           | ❌     | ❌     | Performs all given effects in order, max 5                                                                                                    |

¹ The effects are performed as normal, with the `filter` of the effects updated to only accept the targeted cards. For example:
- `AllPlayerCards` will perform the effect on all targeted cards (on the field), ignoring all other cards on the field
- `TargetPlayerCard` has the player choose another target(s) out of the original targeted cards (on the field)
s
### Choose From List

| Name                              | Args                     | Target | Filter | Description                                                                              |
| --------------------------------- | ------------------------ | ------ | ------ | ---------------------------------------------------------------------------------------- |
| `ChooseAmountFromList`            | `amount`, `effectName[]` | ❌     | ❌     | Player chooses X amount of effects from the given list, max 5                            |
| `ChooseAmountFromListWithRepeats` | `amount`, `effectName[]` | ❌     | ❌     | Player chooses X effects from the list, and the same effect may be chosen multiple times |
| `ChooseFromList`                  | `effectName[]`           | ❌     | ❌     | Player chooses 1 effect from the given list, max 5                                       |
| `RollDice`                        | `effectName[]`¹          | ❌     | ❌     | Roll a dice, and perform the effect at the index corresponding to the result             |

¹ `RollDice`'s effect list takes exactly 6 values, as opposed to the normal 5. Names can be left blank or use `_` as a blank or discarded name.

## Other Effects

| Name                            | Args                           | Target | Filter | Description                                                                                           |
| ------------------------------- | ------------------------------ | ------ | ------ | ----------------------------------------------------------------------------------------------------- |
| `Evolve`                        |                                | ✅     | ✅     | Evolves target card, as long as a valid target is in the Evolve Deck                                  |
| `EvolveNotOncePerTurn`          |                                | ✅     | ✅     | Evolves target card without the once-per-turn restriction                                             |
| `GiveAbility`                   | `effectName`                   | ✅     | ✅     | Give ability with specified name from *this card* to target card                                      |
| `GiveAbilityEndOfTurn`          | `effectName`                   | ✅     | ✅     | Give ability with specified name from *this card* to target card until end of turn                    |
| `GiveTrait`                     | `trait`                        | ✅     | ✅     | Give specified trait to target card                                                                   |
| `Steal`                         |                                | ✅     | ✅     | ⚠️ Not implemented ⚠️                                                                                 |
| `StealAndTarget`                | `effectName[]`                 | ✅     | ✅     | ⚠️ Not implemented ⚠️                                                                                 |
| `Shuffle`<br>`ShuffleDeck`      |                                | ✅     | ❌     | Shuffle target player's deck                                                                          |
| `CheckTop`                      | `amount`, `cardCheckActions[]` | ❌     | ❌     | See [Check Top Deck](#check-top-deck) section                                                         |
| `Complex` /<br>`ComplexEffect`  | `function`                     | ❌     | ❌     | Perform complex effect using custom language logic<br>See [Complex Effect][Complex Effect] page       |
| `ExtraTurn`                     |                                | ❌     | ❌     |                                                                                                       |
| `EvolveSelectTarget`            | `filter`                       | ❌     | ❌     | Evolve this card into a chosen card from evolve deck matching given filter                            |
| `FlipEvolveDeckFaceDown`        | `filter`                       | ❌     | ❌     | Flips all face up cards (matching filter, if given) in evolve deck to face down                       |
| `FlipEvolveDeckFaceDown`        | `filter`, `amount`             | ❌     | ❌     | Flip X target face up cards in evolve deck to face down                                               |
| `MinusCostNextCardEndOfTurn`    | `amount`, `filter`             | ❌     | ❌     | Next card (matching filter, if given) costs X less to play for the rest of this turn                  |
| `MinusCostNextCardEndOfTurnEx`  | `amount`, `filter`             | ❌     | ❌     | Next card from the EX area (matching filter, if given) costs X less to play for the rest of this turn |
| `MinusNextLeaderDamageThisTurn` | `amount`                       | ❌     | ❌     | Reduces the next damage dealt to your leader this turn by X                                           |
| `Fuse`                          | `effectName[]`                 | ❌     | ❌     | Move cards from hand to EX area, then perform the given effects as `Sequence`                         |
| `RevealTop`                     | `amount`, `cardCheckActions[]` | ❌     | ❌     | Version of `CheckTop`, but the cards are also revealed to the opponent                                |

### Check Top Deck
The `CheckTop` effect and its unique argument, `cardCheckActions[]`, is used to perform actions from the top of the deck, such as scrying or milling. A maximum of 3 check actions can be provided.

The `amount` parameter is the initial amount of cards revealed for the effect.

Card check actions are defined using one of the following syntaxes, with each action enclosed in parentheses:
```
(<action>)
(<action>, <amount>)
(<action>, <filter>, <amount>)
(<action>, <filter>, <amount>, <effectName>)
```

- `action` is the type of action to perform (see list below)
- `amount` is the amount of cards selected to perform the effect on. Can be a raw `int`, [value function][Value Function], or a min/max value (format: `m(<min>,<max>)`)
   - If an amount is not required and not specified, the action targets all remaining cards
- `filter` is the [filter function][Filter Function] to use to determine valid action targets
- `effectName` is the name of an effect, used for `XAndTarget` check actions, and functions similarly to other `XAndTarget` card effects

| Action               | Requires Amount | Description                                                                                                              |
| -------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `Hand`               | ❌              | Adds selected cards to hand                                                                                              |
| `Cemetery`           | ✅              | Sends selected cards to the cemetery                                                                                     |
| `Field`              | ❌              | Puts selected cards onto the field                                                                                       |
| `FieldAndTarget`     | ✅              | Puts selected cards onto the field and performs the given effect on that card                                            |
| `BottomDeck`         | ❌              | Puts selected cards onto the bottom of the deck, in order of selection                                                   |
| `TopOrBottomDeck`    | ❌              | Player chooses to put selected cards to the top or bottom of the deck, in order of selection                             |
| `ExArea`             | ❌              | Puts selected cards into the EX area                                                                                     |
| `ExAreaAndTarget`    | ✅              | Puts selected cards into the EX area and performs the given effect on that card                                          |
| `HandOrExArea`       | ❌              | Player chooses to add selected cards to their hand or the EX area                                                        |
| `TopDeckSameOrder`   | ❌              | Returns all remaining cards to top of the deck, retaining card order                                                     |
| `TopDeckAnyOrder`    | ❌              | ⚠️ Not implemented ⚠️                                                                                                    |
| `BottomDeckAnyOrder` | ❌              | Sends all remaining cards to the bottom of the deck, retaining card order<br>Players can reorder cards before confirming |
| `BottomDeckShuffled` | ❌              | Sends all remaining cards to the bottom of the deck in a random order                                                    |

After all given actions are performed, any remaining cards revealed are returned to the top of the deck in their initial order (as if `TopDeckSameOrder` was called as the last action).

Examples:
```
// "Look at the top card of your deck. You may put it into your cemetery."

effect CheckTop(1, (Cemetery, m(0,1)));


// "Look at the top 4 cards of your deck. You may reveal a spell from among them and put it into your hand. You may put a spell from among them into your cemetery. Put the rest on the bottom of your deck in any order."

effect CheckTop(4, (Hand, S, m(0,1)), (Cemetery, S, m(0,1)), (BottomDeckAnyOrder));
```


### Fuse
The `Fuse` effect comes with two main parts: the `Fuse` effect itself and the `FuseCost` effect cost. The cost contains the core logic for fuse, including the call for the `OnFuse` trigger. The `Fuse` effect is actually just a shortcut for `HandToExArea` and `Sequence` combined into one and technically does not contain any core logic for fuse.

Because fuse is always done from the hand, the `ActFromHand` trigger must be used as the ability trigger.

Syntax:

```
ability ActFromHand {
	cost (FuseCost, <amount>, <filter>);
	effect Fuse(<effectName[]>);
}
```

To reference to cost paid for fuse in any performed effects, such as "Fuse X cards: do \<effect\> X times", you must use `ComplexEffect` to handle fetching data from the cost. When doing so:

- Since the core functionality of `Fuse` is actually handled in `FuseCost`, the cost paid from the `ComplexEffect` must use `FuseCost` 
	- Note that the `FuseCost` must be on a separate effect from the `ComplexEffect`, as it must be paid from inside the complex effect to reference the data, not beforehand
	- This must be done in order to trigger `OnFuse` abilities
- Because the cost is not inside of the act ability, a `condition` needs to be added to prevent the ability being activated illegally:
	- Check for if cost can be paid (valid targets in hand or EX area)
	- If an open slot is in the EX area (`x() < 5`)

Example syntax for using fuse via `ComplexEffect`:

```
# Sinciro, Heir to Usurpation (BP20-020 Swordcraft)
# [act] Fuse X Loot cards that cost 1 or more: Place X fusion counters on this. X must be 2 or less.

ability ActFromHand {
	condition [H(t(Loot)p(1,99)) | x(t(Loot)p(1,99))] & x()<5;
	effect ComplexEffect(
		let x = payCost(Fuse).movedCards
		performCostless Fuse
		perform Counters { amount = x }
	);
}
ability Spell name Fuse {
	cost (FuseCost, m(0,2), t(Loot)p(1,99));
	effect Fuse();
}
ability Spell name Counters {
	effect GiveCounters(Fusion, _) to Self;
}
```

------------------------------

# Passive Effect List
Passive abilities (using the `Passive` trigger) have a separate list of effects from regular abilities:

| Name                       | Args                                | Has Target | Has Filter | Description                                                                           |
| -------------------------- | ----------------------------------- | ---------- | ---------- | ------------------------------------------------------------------------------------- |
| `GiveAbility`              | `effectName`, `passiveDuration`     | ❌         | ✅         | Give ability with specified name from *this card* to valid card                       |
| `GiveKeyword`              | `keyword`, `passiveDuration`        | ❌         | ✅         | Gives X [keyword](#keywords) to valid cards on field                                  |
| `GiveName`                 | `name`, `passiveDuration`           | ❌         | ✅         | Give valid cards additional name                                                      |
| `GiveStat`                 | `stat`, `amount`, `passiveDuration` | ❌         | ✅         | Gives X stat boost to valid cards on field<br>`amount` must be a constant integer     |
| `GiveTrait`                | `trait`, `passiveDuration`          | ❌         | ✅         | Give valid cards additional trait                                                     |
| `MinusCostOther`           | `amount`, `passiveDuration`         | ❌         | ✅         | Reduces play point cost of all valid targets in hand and EX area by specified amount  |
| `MinusCostOtherEx`         | `amount`, `passiveDuration`         | ❌         | ✅         | Reduces play point cost of all valid targets in the EX area by specified amount       |
| `DynamicPlusAbilityDamage` | `amount`, `passiveDuration`         | ❌         | ❌         | Increases damage dealt by this card's abilities, calculated each time damage is dealt |

Passive effects only support the following targets modes:
- `Self`
- `AllPlayerCards`

## Modified Cost Effects
Modify cost abilities (using the `ModifiedCost` trigger) also have a separate list of effects, which handle non-standard card costs:

| Name                | Args     | Has Target | Has Filter | Description                                                                                                                                                                                                          |
| ------------------- | -------- | ---------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AdditionalCost`    |          | ❌         | ❌         | Define an additional cost must be paid to play this card on top if their play point cost<br>Can also be used to define a `condition` parameter to play a card                                                        |
| `AlternateCost`     |          | ❌         | ❌         | Defines that the card has an alternate cost that can be used instead of their normal play point cost<br>The specific alt cost must be defined as a cost in the ability definition (outside of the effect definition) |
| `ReducedCost`       | `amount` | ❌         | ❌         | Reduces the base play point cost by the given amount<br>Negative reduce amount (increased cost) is not supported<br>Final cost will be clamped to 0 or higher                                                        |
| `ReducedCostFromEx` | `amount` | ❌         | ❌         | Reduces the base play point cost by the given amount when played from the EX area<br>Final cost will be clamped to 0 or higher                                                                                       |

Modified costs only apply to cards played from hand or the EX area

------------------------------

# List of Effect Arguments

| Name                   | Type                               | Notes                                                                                                                                                                                           |
| ---------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amount`               | [Value Function][Value Function]   |                                                                                                                                                                                                 |
| `cardCheckActions[]`   | List of Actions                    | See [Check Top Deck](#check-top-deck) section<br>Minimum of 1, maximum of 3                                                                                                                     |
| `counter`              | Counter                            |                                                                                                                                                                                                 |
| `effectName`           | String                             | The defined `name` of an ability on this card                                                                                                                                                   |
| `effectName[]`         | List of Strings                    | List of strings, each one being the defined `name` of an ability, separated by commas. Quotation marks optional.<br>Minimum of 1, maximum of 5¹                                                 |
| `filter`               | [Filter Function][Filter Function] | Only applicable when used as an arg and *not* a target modifier (when inside parentheses, and not after the `to` keyword)                                                                       |
| `filteredSearchAction` | List of `filter`, `searchAction`   | Pairs of `filter` and `searchAction` args for the `SearchFilteredOptions` effect (see example)<br>Minimum of 1, maximum of 3                                                                    |
| `keyword`              | [Keyword][Keywords]                |                                                                                                                                                                                                 |
| `passiveDuration`      | Enum                               | - `WhileOnField`<br>- `PlayerTurn`<br>- `OpponentTurn`                                                                                                                                          |
| `searchAction`         | Enum                               | - `Hand`<br>- `Cemetery`<br>- `Field`<br>- `ExArea`                                                                                                                                             |
| `stat`                 | Enum                               | - `Attack` or `Atk`<br>- `Defense` or `Def`<br>- `AttackDefense` or `AtkDef`<br>- `EvolveCost`<br>- `Cost`<br>- `MaxPlayPoints` or `MaxPP`<br>- `PlayPoints` or `PP`<br>- `EvolvePoint` or `EP` |
| `tokenName`            | String                             | Must surround in quotes if the name contains a comma                                                                                                                                            |
| `tokenOption`          | Enum                               | - `Field`<br>- `ExArea`<br>- `FieldOverflowToEx`<br>- `ChooseForEachFieldOrEx`                                                                                                                  |
| `trait`                | String                             | Name of a card trait. Case-sensitive                                                                                                                                                            |

¹ `RollDice`'s effect list takes in up to 6 values instead of the normal 5

[Filter Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Filter-Functions
[Keywords]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Keywords-Counters
[Value Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Value-Functions
[Complex Effect]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Effect-Complex-Effect
