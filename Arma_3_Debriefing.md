From Bohemia Interactive Community

(Redirected from [Arma 3 Debriefing](index "Arma 3 Debriefing"))  

Category: [Mission Editing](offline_stub "Category:Mission Editing")

Arma 3 introduces new debriefing screen style. It completely replaces the old [Briefing.html](Briefing "Briefing.html") system which is no longer supported.

* [![Closing Shot](/wikidata/images/thumb/1/19/A3_closingShot.jpg/534px-A3_closingShot.jpg)](offline_stub "Closing Shot")

  Closing Shot
* [![Debriefing - Summary](/wikidata/images/thumb/b/b7/A3_debriefing.jpg/534px-A3_debriefing.jpg)](offline_stub "Debriefing - Summary")

  Debriefing - Summary
* [![Debriefing - Statistics](/wikidata/images/thumb/6/6c/A3_debriefing_stats.jpg/534px-A3_debriefing_stats.jpg)](offline_stub "Debriefing - Statistics")

  Debriefing - Statistics

## Execution

**Mission debriefing** is displayed automatically upon mission end, unless the [debriefing](Description.ext#debriefing "Description.ext") entry is set to 0 in *[Description.ext](Description.ext "Description.ext")*.

In order to show a **closing shot**, you have to use [BIS_fnc_endMission](BIS_fnc_endMission "BIS fnc endMission") / [BIS_fnc_endMissionServer](BIS_fnc_endMissionServer "BIS fnc endMissionServer") instead of calling scripting commands [endMission](endMission "endMission") / [failMission](failMission "failMission") directly:

// Singleplayer / client-side
"end1" <call> <BIS_fnc_endMission>;

// Multiplayer / server-side
["end1"] <remoteExec> ["BIS_fnc_endMission"]; // post Arma 3 v1.50
"end1" <call> <BIS_fnc_endMissionServer>; // pre Arma 3 v1.50

## Configuration

### Debriefing

**config.cpp** or **description.ext**:

```
class CfgDebriefing
{
	class End1
	{
		title = "Mission Completed";
		subtitle = "";
		description = "You successfully rescued our forces and neutralized the spotters, despite being forced to retreat.";
		pictureBackground = "";
		picture = "b_inf";
		pictureColor[] = { 0.0, 0.3, 0.6, 1 };
	};
};
```

Most of the params are shared both by the closing shot and by debriefing screen, see a table below:

* **title**: Ending main title. Default text (MISSION ACCOMPLISHED or MISSION FAILED, based on the ending type) is displayed when the param is missing.
* **subtitle**: Ending subtitle, further explaining the ending. Optional, no subtitle is displayed when the param is missing.
* **description**: Detailed description of the ending. Not available in closing shot. Optional, no description is displayed when the param is missing.
* **pictureBackground**: 2:1 picture displayed in the background. When undefined, [loading screen](Description.ext#loadScreen "Description.ext") is used instead (can be disabled by defining as empty string).
* **picture**: 1:1 icon, used mainly in multiplayer missions. Optional, no picture is displayed when the param is missing. Can be either link to a texture, or CfgMarkers class.
* **pictureColor**: Picture color. Optional, white is used when the param is missing.

### Disabling

In order to disable the debriefing completely, use following param:

```
debriefing = 0;
```

Default value is 1 (enabled). Debriefing cannot be disabled in multiplayer.

### Default Lose Debriefing

In order to change the default loss debriefing (used when all players on one side have died in multiplayer, for example), you can override loser class:

```
class CfgDebriefing
{
	class loser
	{
		title = "You all died!";
		subtitle = "";
		description = "Everyone is dead.";
		pictureBackground = "";
		picture = "KIA";
		pictureColor[] = { 0.6, 0.1, 0.2, 1 };
	};
};
```

### Custom Sections

**description.ext**:

```
class CfgDebriefingSections
{
	class Loot
	{
		title = "Collected weapons";
		variable = "BIS_loot";
	};
};
```

* **title**: Section title displayed in horizontal listbox
* **variable**: [missionNamespace](missionNamespace "missionNamespace") variable containing string to be shown. It will be parsed and displayed as [structured text](Structured_Text "Structured Text"). When empty, section won't be visible at all.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Debriefing&oldid=363304>"

[Category](offline_stub "Special:Categories"):

* [Mission Editing](offline_stub "Category:Mission Editing")