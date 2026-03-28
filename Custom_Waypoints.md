From Bohemia Interactive Community

Category: [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

Custom waypoints are a new feature introduced in [Take On Helicopters](offline_stub "Category:Take On Helicopters").
It enables community coders to add a new waypoint with all its complex functionality to easily accessible [waypoint menu](Mission_Editor__Waypoints "Mission Editor: Waypoints").

Custom waypoints are a shell for already existing [scripted waypoints](Mission_Editor__Waypoints#Scripted "Mission Editor: Waypoints"), where path to the executed script had to be typed in manually.
New system avoids using any abolute path and wraps all the functionality in simple-to-use user interface.

Note that when you select a custom waypoint, *Script* field changes to *Arguments*, where you can pass additional data to the waypoint.

## List

* [LAND](BIS_fnc_wpLand "BIS fnc wpLand")
* [COUNTDOWN](BIS_fnc_wpTimed "BIS fnc wpTimed")
* [CHECKPOINT](BIS_fnc_wpCheckpoint "BIS fnc wpCheckpoint")
* [CIRCLE](BIS_fnc_wpAngle "BIS fnc wpAngle")
* [FLY STEADY](BIS_fnc_wpSteady "BIS fnc wpSteady")
* [FORMATION](BIS_fnc_wpFormation "BIS fnc wpFormation")
* [TRANSPORT](BIS_fnc_wpTransport "BIS fnc wpTransport")
* [WINCH LOAD](BIS_fnc_wpWinchLoad "BIS fnc wpWinchLoad")
* [ATTACH SLINGLOAD](BIS_fnc_wpSlingLoadAttach "BIS fnc wpSlingLoadAttach")
* [DETACH SLINGLOAD](BIS_fnc_wpSlingLoadDetach "BIS fnc wpSlingLoadDetach")
* [DROP SLINGLOAD](BIS_fnc_wpSlingLoadDrop "BIS fnc wpSlingLoadDrop")
* [FAST-ROPE](BIS_fnc_wpFastRope "BIS fnc wpFastRope")
* [AEROBATICS](BIS_fnc_wpAerobatics "BIS fnc wpAerobatics")
* [RESTRICTED](BIS_fnc_wpRestricted "BIS fnc wpRestricted")
* [HOVER](BIS_fnc_wpHover "BIS fnc wpHover")

## Config

```
class CfgWaypoints
{
	//--- Waypoints category class
	class HSim
	{
		//--- Waypoints category description (visible in menu)
		displayName = "$STR_HSIM_cfgWaypoints_HSim";

		//--- Waypoint class
		class wpLand
		{
			//--- Waypoint description (visible in menu)
			displayName = "Land";

			//--- Path to executed scripts
			file = "hsim\Modules_H\functions\waypoints\fn_wpLand.sqf";
		};
	};
};
```

## Scripts

By default, all official waypoints are executing [Functions](Take_On_Helicopters__Functions_Library "Take On Helicopters: Functions Library") that can be also called manually, outside of waypoint structure.
To achieve it, all of these functions are [including](PreProcessor_Commands#.23include "PreProcessor Commands") custom header, which recognises execution type and initialises params correctly:

```
#include "\HSim\Modules_H\functions\Waypoints\variableSettings.hpp"
```

### Execution Methods

#### Waypoint (Editor)

[![](/wikidata/images/thumb/b/b8/tkoh_editor_waypoints_custom.jpg/300px-tkoh_editor_waypoints_custom.jpg)](offline_stub)

Custom waypoint settings

Default use. Waypoint is selected in menu, arguments are typed in *Arguments* field (see attached picture).

Arguments are passed as [Array](Array "Array"), whose content differs for every waypoint.

For example, for [BIS_fnc_wpTimed](BIS_fnc_wpTimed "BIS fnc wpTimed") (COUNTDOWN), it can look like this:

[{ <hintC> "You failed!" }, 60, <true>]

If no arguments are set, default values are used.

#### Waypoint (Script)

Attach function to given waypoint. Function waits until waypoint becomes active

```
[group,id,<arguments>] spawn <functionName>;
```

* **group**: [Group](Group "Group")
* **id**: [Number](Number "Number") - [Waypoint](Waypoint "Waypoint") id

Code is [done](scriptDone "scriptDone") when waypoint conditions were met.

#### Function

Run function with given params.

```
[object,target,completionRadius,<arguments>] spawn <functionName>;
```

* **object**: [Object](Object "Object") - object to which waypoint belongs
* **target**: [Array](Array "Array") or [Object](Object "Object") - position or target where waypoint is placed
* **completionRadius**: [Number](Number "Number") - completion radius in which waypoint is finished
* **<arguments>** - arguments specific for every waypoint type

Code is [done](scriptDone "scriptDone") when waypoint conditions were met.

#### Action

Executed by [addAction](addAction "addAction") command.

```
OBJECT addAction [
	"Action Name",
	"<functionName>" call BIS_fnc_functionPath,
	<arguments>,
	...
];
```

#### Header Variables

Header declares local variables, which can be used by waypoint script:

* **_params**: [Array](Array "Array") - passed arguments
* **_group**: [Group](Group "Group")
* **_wp**: [Array](Array "Array") - assigned waypoint (current waypoint for Function and Action activation)
* **_wpID**: [Number](Number "Number") - waypoint ID
* **_wpPos**: [Array](Array "Array") - waypoint position
* **_target**: [Object](Object "Object") - waypoint target. [objNull](objNull "objNull") if none was set (e.g. when position is used only)
* **_veh**: [Object](Object "Object") - vehicle of group leader
* **_completionRadius**: [Number](Number "Number") - waypoint completion radius (Default: 420 m)
* **_statements**: [Array](Array "Array") - waypoint statements (Default: ["true","",""])
* **_condition**: [Code](Code "Code") - waypoint condition from _statements (Default: {true})
* **_isExpired**: [Code](Code "Code") - code for checking if waypoint is still valid. Exit when true in every loop. Always false for Function and Action execution
* **_fnc_addRating**: [Code](Code "Code") - adds rating to all waypoint group members. Passed argument is [Number](Number "Number") - added rating, later multiplied by bis_wpRating

Retrieved from "<https://community.bistudio.com/wiki?title=Custom_Waypoints&oldid=376876>"

[Category](offline_stub "Special:Categories"):

* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")