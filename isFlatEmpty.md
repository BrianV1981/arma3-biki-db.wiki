From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks given position against given filter params. Filter includes checks for:

    * If there are any objects closer than given distance from given position (in 2D)
    * If the area around position is flat enough to match given gradient
    * If the given position is over water or land
    * If the given position is over shore line

    The gradient seems to correlate with general hill steepness: 0.1 (10%) ~6°, 0.5 (50%) ~27°, 1.0 (100%) ~45°, etc.

    ⓘ

    See also [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos").

Problems:
:   * Objects accounted for proximity check seem to be static objects. Nearby vehicles and units do not seem to affect the output
    * Given position will be magically transferred into given position + [getTerrainHeightASL](getTerrainHeightASL "getTerrainHeightASL") value
    * The second element must be -1 (≤ 0 really) at all times, otherwise command becomes unusable
    * The command might be a bit heavy on computations so avoid frequent and large area checks

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   position isFlatEmpty [minDistance, mode, maxGradient, maxGradientRadius, overLandOrWater, shoreLine, ignoreObject]

Parameters:
:   position: [PositionAGL](Position#PositionAGL "Position")
:   minDistance: [Number](Number "Number") - (Optional, default -1) minimum (2D) distance from other objects (range 0..50). -1 to ignore proximity check
:   mode: [Number](Number "Number") - (Optional, default -1) position check mode (**ALWAYS USE DEFAULT VALUE**)
:   maxGradient: [Number](Number "Number") - (Optional, default -1) maximum terrain steepness allowed. -1 to ignore
:   maxGradientRadius: [Number](Number "Number") - (Optional, default 1) how far to extend gradient check
:   overLandOrWater: [Number](Number "Number") - (Optional, default 0)

    * 0: position cannot be over water
    * 2: position cannot be over land
    * -1 to ignore
:   shoreLine: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false"))

    * [true](true "true"): position is over shoreline (< ~25 m from water)
    * [false](false "false") to ignore
:   ignoreObject: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) object to ignore in proximity checks. [objNull](objNull "objNull") to ignore

Return Value:
:   [Array](Array "Array") - empty array [] if check failed or [PositionASL](Position#PositionASL "Position") if succeded. Resulting position will be original [PositionAGL](Position#PositionAGL "Position") + [getTerrainHeightASL](getTerrainHeightASL "getTerrainHeightASL")

### Examples

Example 1:
:   Check if player position is over land:

    _overLand [=](a___b) [!](__a)(<position> <player> isFlatEmpty [-1, -1, -1, -1, 0, <false>] <isEqualTo> []);

Example 2:
:   Check if player position is over shore line:

    _overShore [=](a___b) [!](__a)(<position> <player> isFlatEmpty [-1, -1, -1, -1, 0, <true>] <isEqualTo> []);

Example 3:
:   Check if player position is over water:

    _overWater [=](a___b) [!](__a)(<position> <player> isFlatEmpty [-1, -1, -1, -1, 2, <false>] <isEqualTo> []);

Example 4:
:   Check if no object is closer than 5m to player position:

    _isEmpty [=](a___b) [!](__a)(<position> <player> isFlatEmpty [5, -1, -1, -1, -1, <false>, <player>] <isEqualTo> []);

Example 5:
:   Check if area 10m around player position is relatively flat:

    _isFlat [=](a___b) [!](__a)(<position> <player> isFlatEmpty [-1, -1, 0.3, 10, -1] <isEqualTo> []);

Example 6:
:   Check if area 15m around player position is very flat and empty:

    _isFlatEmpty [=](a___b) [!](__a)(<position> <player> isFlatEmpty [15, -1, 0.1, 15, -1, <false>, <player>] <isEqualTo> []);

### Additional Information

See also:
:   [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos") [selectBestPlaces](selectBestPlaces "selectBestPlaces") [findEmptyPosition](findEmptyPosition "findEmptyPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isFlatEmpty&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 24, 2016 - 17:18 (UTC)
:   When this command is instructed to check if area at given position is empty it takes into account the radius of the bounding sphere of surrounding objects. Because of this, the high voltage columns such as "Land_HighVoltageColumnWire_F" and such objects may appear extremely large to the calculations and the position will be rejected even if visually it doesn't look too bad. To avoid this, use [findEmptyPosition](findEmptyPosition "findEmptyPosition") command first to find guaranteed empty position, then pass the result to isFlatEmpty making sure you switched off proximity check by setting 1st param to -1. For example:

    // Check if given position is flat and empty within 1m radius
    [4274.66,12113,0.00139618] isFlatEmpty [1, -1, 0.1, 1, -1, <false>, <objNull>]; // []

    The result suggests it is not flat and empty.

    // Check if given position is flat within 1m radius
    [4274.66,12113,0.00139618] isFlatEmpty [-1, -1, 0.1, 1, -1, <false>, <objNull>]; // [4274.66,12113,48.3209]

    The result suggests it is.

    // Check if given position is empty within 1m radius
    [4274.66,12113,0.00139618] isFlatEmpty [1, -1, -1, -1, -1, <false>, <objNull>]; // []

    The result suggests it is not empty. But the position is in the middle of a road and there is nothing within 1m but there is "Land_HighVoltageColumnWire_F" not far.

    // Check if given position is empty within 1m radius ignoring nearest "Land_HighVoltageColumnWire_F"
    [4274.66,12113,0.00139618] isFlatEmpty [1, -1, -1, 1, -1, <false>, <nearestObject> [[4274.66,12113,0.00139618], "Land_HighVoltageColumnWire_F"]]; // [4274.66,12113,48.3209]

    The result now suggests it is empty. So instead of relying on internal proximity check we can combine both commands:

    fnc_isFlatEmpty [=](a___b)
    {
    <params> ["_pos", "_params"];
    _pos [=](a___b) _pos <findEmptyPosition> [0, _params <select> 0];
    <if> (_pos <isEqualTo> []) <exitWith> {[]};
    _params [=](a___b) [+](_)_params;
    _params <set> [0, -1];
    _pos [=](a___b) _pos isFlatEmpty _params;
    <if> (_pos <isEqualTo> []) <exitWith> {[]};
    _pos
    };
    // Test
    [[4274.66,12113,0.00139618], [1, -1, 0.1, 1, -1, <false>, <objNull>]] <call> fnc_isFlatEmpty; // [4274.53,12113,48.3175]

Retrieved from "<https://community.bistudio.com/wiki?title=isFlatEmpty&oldid=377421>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")