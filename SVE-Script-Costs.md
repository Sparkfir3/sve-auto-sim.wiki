The cost for an ability is defined as such:

```
ability <trigger> {
	cost (cost1), (cost2), ...;
	effect ...;
}
```

After the `cost` keyword, any number of cost parameters can be defined, with each cost being wrapped in parentheses and separated by commas.

Reminder that all ability parameters must end with a semicolon.

# List of Costs

| Syntax                                                                                                 | Description                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `(PP, <amount>)`                                                                                       | Pay X play points                                                                                                                                  |
| `(EP, <amount>)`                                                                                       | Pay X evolve points                                                                                                                                |
| `(EngageSelf)`                                                                                         | Engage this card (that is performing the effect)¹                                                                                                  |
| `(Engage, <target>, <filter>)`                                                                         | Engage target card                                                                                                                                 |
| `(RemoveCounters, <keyword>, <amount>)`<br>`(RemoveCounters, <keyword>, <amount>, <target>, <filter>)` | Remove X counters from target card, matching the given [filter function][Filter Function] if provided ¹<br>If `amount` is not given, defaults to 1 |
| `(EarthRite)`<br>`(EarthRite, <amount>)`                                                               | Remove X Stack counters from an amulet on your field<br>If `amount` is not given, defaults to 1                                                    |
| `(Discard, <amount>)`<br>`(Discard, <amount>, <filter>)`                                               | Discard X cards, matching the given filter function if provided                                                                                    |
| `(DiscardRandom, <amount>)`                                                                            | Discard X cards randomly                                                                                                                           |
| `(HandToExArea, <amount>, <filter>)`                                                                   | Place X cards from hand onto EX area                                                                                                               |
| `(BanishTopDeck, <amount>)`                                                                            | Banish X cards from the top of the player's deck                                                                                                   |
| `(BanishFromCemetery, <amount>)`<br>`(BanishFromCemetery, <amount>, <filter>)`                         | Banish X cards from cemetery, matching the given filter function if provided                                                                       |
| `(LeaderDefense, <amount>)`                                                                            | Give your leader -X defense                                                                                                                        |
| `(SendToCemetery, <target>)`<br>`(SendToCemetery, <target>, <filter>)`                                 | Send target card(s) from field to cemetery, matching the given filter function if provided ²                                                       |
| `(SendToExArea, <target>)`<br>`(SendToExArea, <target>, <filter>)`                                     | Send target card(s) from field to EX area, matching the given filter function if provided ²                                                        |
| `(ReturnToHand, <target>)`<br>`(ReturnToHand, <target>, <filter>)`                                     | Return target card(s) from field to owner's hand, matching the given filter function if provided ²                                                 |
| `(Banish, <target>)`<br>`(Banish, <target>, <filter>)`                                                 | Banishes target card(s) from field, matching the given filter function if provided ²                                                               |
| `(FuseCost, <amount>, <filter>)`                                                                       | Discord or bury from EX area X cards matching filter. Required for `Fuse` effect ³                                                                 |

¹ Untested for use outside of Act abilities

² Only supports the following target modes. Other modes might work but are untested.
- `Self`
- `AllPlayerCards`
- `TargetPlayerCard`

³ See [[SVE Script Effect List#Fuse]] for more details 

---

# Costs Properties

Cost properties (also referred to in the code as "internal costs") are assigned like normal costs, but aren't literal "costs" that are paid for an ability. They're effectively tags or properties for costs/abilities, to give additional information.

| Syntax                | Description                                                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `(GivenAbility)`      | Intended for the `GiveAbility` effects, and prevents this ability from triggering on this card<br>This cost is internally removed when given to another card |
| `(IgnorePrompt)`      | The prompt for whether or not the player wants to pay the cost for this ability is skipped, and the cost is forcefully paid¹                                 |
| `(OncePerTurn)`       | This ability can be used once per turn                                                                                                                       |
| `(TwicePerTurn)`      | This ability can be used twice per turn                                                                                                                      |
| `(ThreeTimesPerTurn)` | This ability can be used three times per turn                                                                                                                |
| `(FourTimesPerTurn)`  | This ability can be used four times per turn                                                                                                                 |
| `(Optional)`          | This ability is optional, and a prompt to ask if the player wants to perform the effect appears²                                                             |
| `(Quick)`             | This ability is a `Quick` effect<br>Only for use with `Act` abilities (spells should use `keyword Quick`)                                                    |

¹ Only intended for use with `ComplexEffect` and its `payCost` function

² For use with auto-triggered abilities or effect sequences; Redundant on Act abilities


[Filter Function]: https://github.com/Sparkfir3/sve-auto-sim/wiki/SVE-Script-Filter-Functions
