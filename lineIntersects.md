From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Checks for object intersection with a virtual line between two positions. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20"), there is an alternative syntax that does multiple checks in parallel, faster than multiple calls.

    ⓘ

    * Does not work under water.
    * Max hardcoded distance is 1000m.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   lineIntersects [begPos, endPos, objIgnore1, objIgnore2]

Parameters:
:   begPos: [PositionASL](Position#PositionASL "Position")
:   endPos: [PositionASL](Position#PositionASL "Position")
:   objIgnore1: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) object to ignore. When testing intersections from an object/unit/vehicle, pass that object here to prevent intersections inside of the object
:   objIgnore2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) another object to ignore. When testing intersections of a line between two objects, pass the second object here to prevent intersections inside of it being reported

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if an intersection happens with an object (not with terrain)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Alternative Syntax

Syntax:
:   lineIntersects [[element1, element2, ...]]

Parameters:
:   elementN: [Array](Array "Array") with [begPos, endPos, objIgnore1, objIgnore2]

    * begPos: [PositionASL](Position#PositionASL "Position")
    * endPos: [PositionASL](Position#PositionASL "Position")
    * objIgnore1: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) object to ignore. When testing intersections from an object/unit/vehicle, pass that object here to prevent intersections inside of the object
    * objIgnore2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) another object to ignore. When testing intersections of a line between two objects, pass the second object here to prevent intersections inside of it being reported

Return Value:
:   [Array](Array "Array") with [result1, result2, ...] - [true](true "true") if an intersection happens with an object (not with terrain) for the Nth element

### Examples

Example 1:
:   <private> _hasStraightLineToChopper [=](a___b) lineIntersects [<eyePos> <player>, <aimPos> chopper, <player>, chopper];

Example 2:
:   Alternative syntax to check intersections in parallel:

    <private> _enemies [=](a___b) <units> <opfor>;
    <private> _enemyDataArray [=](a___b) _enemies <apply> { [<eyePos> <player>, <aimPos> [_x](Magic_Variables#x), <player>, [_x](Magic_Variables#x)] };
    <private> _result [=](a___b) lineIntersects [_enemyDataArray];

### Additional Information

See also:
:   [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [terrainIntersect](terrainIntersect "terrainIntersect") [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [intersect](intersect "intersect") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lineIntersects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on May 31, 2012 - 10:46 (UTC)
:   Please note the difference:

    * [terrainIntersect](terrainIntersect "terrainIntersect")
    * [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL")
    * lineIntersects
    * [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith")
    * [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs")
    * [intersect](intersect "intersect")

Retrieved from "<https://community.bistudio.com/wiki?title=lineIntersects&oldid=377702>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")