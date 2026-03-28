From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   | Affected by | Not affected by |
    | --- | --- |
    | * [terrain grid](getTerrainGrid "getTerrainGrid") * obstacles * particles (with `blockAIVisibility = 1`) | * [daylight](time "time") * [distance](distance "distance") * [overcast](overcast "overcast") * [fog](fog "fog") |

    Checks if one position is visible from another position and how much.

    ⓘ

    Particles that have blockAIVisibility set to 1 will influence the result, but will never make checkVisibility return 0; an extremely small number will be returned instead.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   [ignore, LOD, ignore2] checkVisibility [beg, end]

Parameters:
:   ignore: [Object](Object "Object") - object to exclude from calculations
:   LOD: [String](String "String") - level of details to use. Possible values are: "FIRE", "VIEW", "GEOM", "IFIRE", and [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") "PHYSX"

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
:   ignore2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) second object to exclude from calculations
:   beg: [PositionASL](Position#PositionASL "Position") - start position
:   end: [PositionASL](Position#PositionASL "Position") - end position

Return Value:
:   [Number](Number "Number") - how much end position is visible to start position in range 0..1, where 1 is fully visible.

### Examples

Example 1:
:   <private> _canSee [=](a___b) [<objNull>, "VIEW"] checkVisibility [<eyePos> <player>, <eyePos> unit1];

### Additional Information

See also:
:   [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [intersect](intersect "intersect") [terrainIntersect](terrainIntersect "terrainIntersect") [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [lineIntersects](lineIntersects "lineIntersects") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [disableRemoteSensors](disableRemoteSensors "disableRemoteSensors")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=checkVisibility&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=checkVisibility&oldid=377827>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")