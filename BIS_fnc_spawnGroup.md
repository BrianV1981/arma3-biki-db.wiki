From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Function which handles the spawning of a dynamic group of characters. The composition of the [group](group "group") can be passed to the function. Alternatively a number can be passed and the function will spawn that amount of characters with a random type.

    ⓘ

    **Before Arma 3** a side's Center must have been created before a group may be spawned either by using [createCenter](createCenter "createCenter") or an editor placed (0% Probability of Presence is fine) unit of the appropriate side.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [position, side, toSpawn, relPositions, ranks, skillRange, ammoRange, randomControls, azimuth, precisePos, maxVehicles] call BIS_fnc_spawnGroup

Parameters:
:   position: [Array](Array "Array") format [Position](Position "Position") - group's starting position
:   side: [Side](Side "Side") - group's side
:   toSpawn - can be one of:

    * [Array](Array "Array") - list of character types
    * [Number](Number "Number") - amount of characters to spawn
    * [Config](Config "Config") - [CfgGroups](CfgGroups "CfgGroups") entry
:   relPositions: [Array](Array "Array") of [Positions](Position "Position") (Optional, default []) a list of relative positions
:   ranks: [Array](Array "Array") of [Strings](String "String")/[Numbers](Number "Number") - (Optional, default []) ranks (see [BIS_fnc_setRank](BIS_fnc_setRank "BIS fnc setRank")) - **must** be same size as *toSpawn*'s array
:   skillRange: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default []) skill range format [min, max]
:   ammoRange: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default []) ammunition range (0..1) format [min, max]
:   randomControls: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default [-1, 1]) to format [minUnits, chance]:

    * minUnits: [Number](Number "Number") - (Optional, default -1) amount of mandatory units
    * chance: [Number](Number "Number") - (Optional, default -1) spawn chance for remaining units in range 0..1
:   azimuth: [Number](Number "Number") - (Optional, default 0) azimuth/[direction](direction "direction")
:   precisePos: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) forces precise position placement
:   maxVehicles: [Number](Number "Number") - (Optional, default 10e10) vehicle number limit

Return Value:
:   [Group](Group "Group")

### Examples

Example 1:
:   Spawn five random EAST units at aPosition:

    [<getPosATL> aPosition, <east>, 5] <call> BIS_fnc_spawnGroup;

Example 2:
:   Spawn a Stryker MGS Platoon at marker "tankSpawn":

    [<getMarkerPos> "tankSpawn", <side> <player>, (<configFile> [>>](config_greater_greater_name) "CfgGroups" [>>](config_greater_greater_name) "West" [>>](config_greater_greater_name) "BIS_US" [>>](config_greater_greater_name) "Armored" [>>](config_greater_greater_name) "US_MGSPlatoon")] <call> BIS_fnc_spawnGroup;

Example 3:
:   Spawn a TK Militia Medic and Soldier at aPos facing south:

    [<getPos> aPos, <east>, ["TK_INS_Bonesetter_EP1", "TK_INS_Soldier_2_EP1"],[],[],[],[],[],180] <call> BIS_fnc_spawnGroup;

### Additional Information

See also:
:   [Category:CfgVehicles](offline_stub "Category:CfgVehicles") [Arma 2: CfgVehicles](Arma_2__CfgVehicles "Arma 2: CfgVehicles") [Arma 3: Assets](Arma_3__Assets "Arma 3: Assets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_spawnGroup&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Snake Plissken](offline_stub "User:Snake Plissken (page does not exist)") - [c](offline_stub "Special:Contributions/Snake Plissken")
:   Posted on Aug 23, 2016 - 02:42 (UTC)
:   Sides are as follow:

    * [west](west "west")/[blufor](blufor "blufor") = BLUFOR
    * [east](east "east")/[opfor](opfor "opfor") = OPFOR
    * [resistance](resistance "resistance")/[independent](independent "independent") = INDEPENDENT
    * [civilian](civilian "civilian") = CIVILIAN.

    To spawn one BLUFOR group ("MARK1" is the name given to a map marker):

    Group_Name_Here [=](a___b) [<getMarkerPos> "MARK1", WEST, ["B_G_Soldier_A_F", "B_G_Soldier_F", "B_G_Soldier_AR_F", "B_G_Soldier_LAT_F"]] <call> BIS_fnc_spawnGroup;

    Or a random group OPFOR of seven units

    Group_Name_Here [=](a___b) [<getMarkerPos> "MARK1", EAST, 7] <call> BIS_fnc_spawnGroup;

    an independent group:

    Group_Name_Here [=](a___b) [<getMarkerPos> "MARK1", INDEPENDENT, ["I_G_Soldier_A_F", "I_G_Soldier_F", "I_G_Soldier_AR_F", "I_G_Soldier_LAT_F"]] <call> BIS_fnc_spawnGroup;

[Cheitan](offline_stub "User:Cheitan") - [c](offline_stub "Special:Contributions/Cheitan")
:   Posted on Aug 02, 2017 - 19:06 (UTC)
:   When using this function for making a dynamic AI spawn, pay attention to the fact that none of the created groups will be marked for auto-deletion when the group become empty (all members dead). It means that it can be very easy to hit the 144 (288 for A3) max groups per side limitation, implying that no more AI or group can be created afterwards. To avoid this issue on Arma 3, don't forget to use [deleteGroupWhenEmpty](deleteGroupWhenEmpty "deleteGroupWhenEmpty") command in your script.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_spawnGroup&oldid=364311>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")