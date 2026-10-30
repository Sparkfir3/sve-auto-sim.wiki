To add new cards, they must be written in an SVE script `.txt` file and imported into the custom sets folder or the Unity editor, and then:
- Compile the SVE scripts
- Create and refine a card text data JSON file
- Update the image downloader to download the new cards

---
# Compiling SVE Scripts

### From the Game

In the [Unity Persistent Data Path folder][Persistent Data Path], go to the `uSVE Sim Team/Unofficial SVE Simulator/Custom Sets` folder (after launching the game at least once). There should be a `Template` folder with the contents:

```
├── Images/
├── Scripts/
├── TextData/
└── DownloadSettings.txt
```

Copy this template folder and rename it to whatever you want. Place your SVE script files into the `Scripts` subfolder, open the game, and press the `Custom Sets` text in the bottom left of the main menu.

Here in the custom sets menu, you can toggle custom sets on/off. Pressing the `Compile Custom Sets` button will compile all custom sets in the `Custom Sets` folder (except the template folder). If no errors appear in the console, the scripts are ready to be used.

After successfully compiling, you can download images from the `DownloadSettings.txt` file (see section below).

### From the Unity Editor

- Place the script (as a `.txt` file) into the `Data/Resources/SveScripts` folder
	- Place into the appropriate subfolder, or create a new one if needed
- In the `MainMenu` scene:
	- Select the `DatabaseController` game object in the hierarchy
	- In the inspector, press the `Generate Library` button
	- If no errors have appeared in the Unity console, the scripts have compiled successfully. Otherwise, fix the errors and try again
	- If the scene is marked as dirty after compiling, do not save/discard all scene changes
- Load the game, and check that the cards appear in the deck builder
	- If the image downloader was not updated beforehand, the cards will appear but without an image

If new effects/keywords/etc are not compiling, make sure that the SVE script parser has been updated to handle the new items correctly.

---
# Creating Card Text Data
Card text data files contain all the text to display for cards and their effects, and should only be created after an SVE script is complete and successfully compiles into the card library.

For details on creating card text data files, see the [Creating Card Text Data][Text Data] page.

---
# Updating the Image Downloader

Image download settings are stored in the following format:

```
<setCode>|<cardType><min>-<max>|...

# Example - SD01 cards 1 to 16
SD01|1-16
# Example - BP01 cards 1 to 180, tokens 1 to 17, leaders 1 to 12
BP01|1-180|T1-17|LD1-12
```

`<cardType>` can be:
- Blank for normal cards
- `T` for tokens
- `LD` for leaders

In the Unity editor, the global download settings are stored in the `Data/SetDownloadSettings.txt` file. These images are automatically downloaded upon launching the game. 

Core downloaded images can be found in the [Unity Persistent Data Path folder][Persistent Data Path], under the subfolder path `uSVE Sim Team/Unofficial SVE Simulator/SVESimData/Images`

For custom sets, the settings are read from the `DownloadSettings.txt` file in the custom set's folder. Only English cards are supported.

After successfully compiling a custom set, the "Download Images" button becomes enabled, and pressing it downloads images to the a `Images` subfolder in the custom set's folder.


[Persistent Data Path]: https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Application-persistentDataPath.html
[Text Data]: https://github.com/Sparkfir3/sve-auto-sim/wiki/Creating-Card-Text-Data
