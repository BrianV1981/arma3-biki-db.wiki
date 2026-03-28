From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks for intersection of terrain between two ASL positions. Returns [true](true "true") if intersects with terrain.
    For AGL variant, see [terrainIntersect](terrainIntersect "terrainIntersect").

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   terrainIntersectASL [start, end]

Parameters:
:   start: [PositionASL](Position#PositionASL "Position") - start position
:   end: [PositionASL](Position#PositionASL "Position") - end position

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _intersects [=](a___b) terrainIntersectASL [<getPosASL> <player>, <getPosASL> chopper];

Example 2:
:   _intersects [=](a___b) terrainIntersectASL [<eyePos> <player>, <eyePos> enemy1];

### Additional Information

See also:
:   [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [intersect](intersect "intersect") [lineIntersects](lineIntersects "lineIntersects") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [terrainIntersect](terrainIntersect "terrainIntersect") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=terrainIntersectASL&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on May 31, 2012 - 10:40 (UTC)
:   Please note the difference:

    * terrainIntersect
    * terrainIntersectASL
    * lineIntersect***s***
    * lineIntersect***s***With
    * lineIntersect***s***Objs
    * intersect

[Rocket](offline_stub "User:Rocket") - [c](offline_stub "Special:Contributions/Rocket")
:   Posted on Jun 01, 2012 - 15:55 (UTC)
:   This command is CPU intensive on the engine, be careful with its use.

[bloodwyn1756](offline_stub "User:Bloodwyn1756") - [c](offline_stub "Special:Contributions/bloodwyn1756")
:   Posted on Mar 02, 2019 - 20:29 (UTC)
:   If one of the two positions is below sea level, the command always returns true.

Retrieved from "<https://community.bistudio.com/wiki?title=terrainIntersectASL&oldid=377458>"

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