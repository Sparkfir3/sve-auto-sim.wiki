Card text data files contain all the text to display for cards and their effects.

# Creating the Text Data File
Text data should only be created after an SVE script is complete and successfully compiles into the card library.

When compiling custom sets, card text data files are generated automatically and placed in a `TextData` subfolder in the custom set's folder.

When working from the Unity editor, to generate a new text data file:
- In the `Data/Resources/CardTextData` folder (and appropriate subfolder), create a new blank `.json` file (must be done in your file explorer)
- In the `DatabaseController` object in the `MainMenu` scene (where you compiled the library/imported the SVE script), under the `Generate Text JSON` button:
	- Place the SVE script in the `Base Script` field
	- Place the new text data JSON in the `Output File` field
	- Press `Invoke`
- The file should now be populated with a JSON array with items for each card in the SVE script

After the file has been generated, it needs to be manually filled out with the text information for each card's abilities.

## Ability Text Data
There are 6 fields for an ability's text data:
- `key` - The name of the ability, as defined in its SVE script file (case sensitive)
- `name` - The display name of the ability, if different from its `key`
	- Generally only applicable for multi-language support (Japanese text support may be added in the future)
- `text` - The complete text of the ability
- `trigger` - The trigger condition of the ability
	- Examples: `[fanfare]` or `[lastwords]`
- `cost` - The ability cost
	- Examples: `[cost01]` or `[engage]`
- `body` - The ability's effect and main text

Fresh text data will contain blank entries for all fields except for `name`, which needs to be added manually if used. `key` will automatically be filled, and `trigger` will sometimes be automatically filled for some triggers that use the default name/key (such as "Fanfare"). All other fields must be manually filled out.

All fields except for `key` and `body` are optional, and any blank optional fields should be removed. If `text` is not given, it will be automatically formatted in-game as:
```
<trigger><cost> <body>
```
With a space separating `body` from `trigger` and `cost`, or no leading space if only `body` is given.

Generally, `text` is only needed if there is unique formatting that doesn't follow this structure, such as triggers that use commas or colons.

The scenarios in which ability text data is displayed are:
- The act ability menu (displays `text`)
- Menu to select an effect to resolve when multiple are active at once (displays `text`)
- When deciding to pay an optional cost for a non-act ability (displays `cost`)
	- Planned: `text` displays as a subtitle
- When selecting an effect's targets or otherwise resolving an effect that requires selection/interaction (displays `text`, planned to use `body` in the future)
- Selecting an option during the `ChooseFromList` effect (displays each ability's `name`, or `key` if name is not given)

Any abilities/effects that will never display any text, such as spell cards or effects for a `Sequence` that don't have any targeting or selecting, do not require text data and can be removed from the text data file.

## Updating Text Data
Effect text data must always be updated manually, but non-effect data (card text, trait, etc.) can be automatically synced with an SVE script file by re-generating the card text data JSON using the existing text data file as the output. This *should* maintain all changes to effect text data while updating the remaining data.

# Text Formatting
In-line icons and symbols, such as `Fanfare` and `Last Words`, should be formatted using text in brackets (case-sensitive). The list of available symbols is:

| Symbol            | Tag                                                                           |
| ----------------- | ----------------------------------------------------------------------------- |
| Attack            | `[attack]`                                                                    |
| Defense           | `[defense]`                                                                   |
| Fanfare           | `[fanfare]`                                                                   |
| Last Words        | `[lastwords]`                                                                 |
| Act               | `[act]`                                                                       |
| Evolve            | `[evolve]`                                                                    |
| Play Point Cost X | `[cost00]` `[cost01]` etc, up to 10                                           |
| Class             | `[forestcraft]` `[swordcraft]` etc<br>OR `[forest]` `[sword]` `[neutral]` etc |
| Engage/Rest       | `[engage]`                                                                    |
| Quick             | `[quick]`                                                                     |
| Quick (Mini)      | `[q]`                                                                         |
| Feed/Carrot       | `[feed]`                                                                      |

# Examples
```
[
  {
    "id": "SD01-001EN",
    "name": "Aria, Fairy Princess",
    "trait": "Pixie / Princess",
    "cardText": "Ward.\n[fanfare] Put up to 9 Fairy tokens onto your field or into your EX area.\nWhile this card is on your field, your other Pixie followers have Rush.",
    "effectText": [
      {
        "key": "Fanfare",
        "trigger": "[fanfare]",
        "body": "Put up to 9 Fairy tokens onto your field or into your EX area."
      }
    ]
  }
]
```
