From Bohemia Interactive Community

Category: [2D Editor](Category_2D_Editor "Category:2D Editor")

[Mission Editor](Mission_Editor "Mission Editor") provides majority of tools required for designing a mission, but finishing touches are usually made outside of it. Briefings, custom scripts, multiplayer settings or final packing are only handled by separate files programs.

## Mission Folder

[![](/wikidata/images/thumb/2/24/editor_folder.jpg/300px-editor_folder.jpg)](File_editor_folder.jpg)

Mission folder with the most common files

### Folder Name

Missions are stored as folders with name composed of mission name set in [Save window](Mission_Editor#Save "Mission Editor") and world name:

```
missionName.worldName
```

Examples:

```
TopGun.abel
SpyGame.Chernarus
Domino.ProvingGrounds_PMC
This.is.Sparta.Altis
```

World names match classes present in *CfgWorlds*.

### Folder Directory

You can find all missions in your [Profile](Profile "Profile") directory.

Single player missions are located in *Missions* folder, multiplayer missions can be found in *MPMissions* folder in same directory.

### Subfolders

Within the mission folder, you can create as many subfolders as desired. As paths in mission are relative, you can refer to such subfolder using:

```
\subFolderName\desiredFile.sqf
```

## Files

[![](/wikidata/images/thumb/0/04/editor_folder_mission.jpg/300px-editor_folder_mission.jpg)](File_editor_folder_mission.jpg)

Example of mission.sqm

### Mission.sqm

*Main article: [Mission.sqm](Mission.sqm "Mission.sqm")*

[![](/wikidata/images/thumb/3/3d/editor_folder_description.jpg/300px-editor_folder_description.jpg)](File_editor_folder_description.jpg)

Example of Description.ext

### Description.ext

*Main article: [Description.ext](Description.ext "Description.ext")*

[![](/wikidata/images/thumb/a/a9/editor_folder_init.jpg/300px-editor_folder_init.jpg)](File_editor_folder_init.jpg)

Example of an *.sqf file

### Scripts

*Main article: [Script File](Script_File "Script File")*

External script files are executed by filename, so they can have any filename the author chooses. There are however several special [Event Scripts](Event_Scripts "Event Scripts") that are automatically executed by the game engine at certain times during the mission.

[![](/wikidata/images/thumb/5/52/editor_folder_fsm.jpg/300px-editor_folder_fsm.jpg)](File_editor_folder_fsm.jpg)

Example of an *.fsm file

### FSM

*Main article: [FSM](FSM "FSM")*

[![](/wikidata/images/thumb/c/c4/editor_folder_overview.jpg/300px-editor_folder_overview.jpg)](File_editor_folder_overview.jpg)

Example of overview.html

### Overview.html

*Main article: [Overview.html](Overview "Overview.html")*

The overview.html contains simple mission description and picture visible in main menu mission selection.

### Briefing.html

*Main article: [Briefing.html](Briefing "Briefing.html")*

File loaded automatically when the mission begins, providing mission plan and notes.

The briefing is broken into 4 main sections:

* Notes
* Plan
* Objectives
* Endings

To preview your briefing whilst in the editor, hold SHIFT while clicking 'Preview'.

Since [Arma 2](Category_Arma_2 "Category:Arma 2"), briefing.html is only used for the debriefing text. For more information see [Arma 2 Briefing creation](briefing "briefing").

Retrieved from "<https://community.bistudio.com/wiki?title=2D_Editor:_External&oldid=353557>"

[Category](Special_Categories "Special:Categories"):

* [2D Editor](Category_2D_Editor "Category:2D Editor")