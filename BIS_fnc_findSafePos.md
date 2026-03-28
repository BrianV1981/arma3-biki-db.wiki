From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   This function generates position on a map according to several given parameters (see diagram).

    [![](/wikidata/images/thumb/1/1b/bis_fnc_findsafepos.jpg/600px-bis_fnc_findsafepos.jpg)](offline_stub)

    Diagram

    The position **pos** will be generated inside an area which resides between **minDist** and **maxDist** from the given **center**. If **objDist** is also specified, the position will be selected **objDist** away from nearest terrain object. If **maxGrad** > 0 then the position will be also checked for how flat the area around is within **objDist** radius. The function can additionally be instructed to generate position specifically on water or land (**waterMode**) or on a shoreline (**shoreMode**). The **shoreLine** param will be ignored if position is not requested specifically on land.

    Additionally, generated position could be checked against the list of blacklisted positions **blacklistPos**. If search for suitable position failed, **defaultPos** position will be used. The format for **defaultPos** is array with 2 positions: [posOnLand, posOnWater].

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")

### Syntax

Syntax:
:   [center, minDist, maxDist, objDist, waterMode, maxGrad, shoreMode, blacklistPos, defaultPos] call BIS_fnc_findSafePos

Parameters:
:   center: (Optional, default []) center position. Can be one of:

    * [Array](Array "Array") - position in format [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position")
    * [Object](Object "Object") - object which position will be used
    * [Nothing](Nothing "Nothing") - when passing empty array [] or nothing, the world's "safePositionAnchor" entry will be used
:   minDist: [Number](Number "Number") - (Optional, default 0) minimum distance from the center position
:   maxDist: [Number](Number "Number") - (Optional, default -1) maximum distance from the center position. If -1, the world's "safePositionRadius" entry will be used
:   objDist: [Number](Number "Number") - (Optional, default 0) minimum distance from the resulting position to the center of nearest object. Specifying quite large distance here will slow the function and might often fail to find suitable position. Recommended value: 0..10
:   waterMode: [Number](Number "Number") - (Optional, default 0) water mode. Can be one of:

    * 0 - cannot be in water
    * 1 - can either be in water or not
    * 2 - must be in water
:   maxGrad: [Number](Number "Number") - (Optional, default 0) maximum terrain gradient (hill steepness). A quite small non-zero value could result in failure to find suitable position. Recommended: 0.1+
:   shoreMode: [Number](Number "Number") - (Optional, default 0) shore mode. Can be one of:

    * 0 - does not have to be at a shore
    * 1 - must be at a shore
:   blacklistPos: [Array](Array "Array") - (Optional, default []) list of blacklisted areas in format [area1, area2, area3... areaN]. Can be one of:

    * [Array](Array "Array") - in format [topLeftCorner, bottomRightCorner] - top and bottom coordinates of blacklisted area
    * [Object](Object "Object") - trigger area
    * [String](String "String") - marker area
    * [Location](Location "Location") - location
    * [Array](Array "Array") - array in format [center, distance] or [center, a, b, angle, rect] or [center, a, b, angle, rect, height]
:   defaultPos: [Array](Array "Array") - (Optional, default []) default position when no position is found. Array format is [landPosition, seaPosition], where:

    * landPosition: [Array](Array "Array") - in format [x,y] or [x,y,z] - default position on land
    * seaPosition: [Array](Array "Array") - in format [x,y] or [x,y,z] - default position on water

Return Value:
:   [Array](Array "Array") - in format [x,y] on success. When position cannot be found at all, default map center position is returned, which will be in format [x,y,0]

### Examples

Example 1:
:   Find position minimum 1m from from player but not further than 150m, not closer than 3m to any other object, not in the water, maximum gradient of 20, not on the shoreline:

    <private> _pos [=](a___b) [<player>, 1, 150, 3, 0, 20, 0] <call> BIS_fnc_findSafePos;

Example 2:
:   <private> _pos [=](a___b) [<getPos> <player>, 2000, 5000, 1, 0, 0.7, 0, [], [<getPos> <player>, <getPos> <player>]] <call> BIS_fnc_findSafePos;

Example 3:
:   <private> _pos [=](a___b) [[], 0, 1000] <call> BIS_fnc_findSafePos;

### Additional Information

See also:
:   [BIS_fnc_randomPosTrigger](BIS_fnc_randomPosTrigger "BIS fnc randomPosTrigger") [BIS_fnc_randomPos](BIS_fnc_randomPos "BIS fnc randomPos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_findSafePos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 15, 2017 - 19:30 (UTC)
:   To make sure position is not inside a building, increase distance to nearest object param.

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Sep 24, 2021 - 22:23 (UTC)
:   If *objDist* > 0, this function will unfortunately treat all roads and trails seen on the map as obstacles to avoid, due to its unfiltered usage of [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_findSafePos&oldid=349938>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")