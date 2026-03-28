From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns intersections under cursor. For more information see [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces").

Execution:
:   [call](call "call")

Groups:
:   [Geometry](offline_stub "Category:Function Group: Geometry")

### Syntax

Syntax:
:   [screenX, screenY, ignoreObj1, ignoreObj2, sortMode, maxResults, LOD1, LOD2] call BIS_fnc_getIntersectionsUnderCursor

Parameters:
:   screenX: [Number](Number "Number") - (Optional, default 0) cursor's X position - see [screenToWorld](screenToWorld "screenToWorld")
:   screenY: [Number](Number "Number") - (Optional, default 0) cursor's Y position - see [screenToWorld](screenToWorld "screenToWorld")
:   ignoreObj1: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) first object to ignore
:   ignoreObj2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) second object to ignore
:   sortMode: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true"): closest to furthest, [false](false "false"): furthest to closest
:   maxResults: [Number](Number "Number") - (Optional, default 1) max results to return. -1 to return every result

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")
:   LOD1: [String](String "String") - (Optional, default "VIEW") primary [LOD](LOD "LOD") to look for intersection. Can be one of:

    * "FIRE"
    * "VIEW"
    * "GEOM"
    * "IFIRE" - ("I" stands for Indirect, *almost* identical to "FIRE")
    * "NONE"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") "PHYSX" - PhysX geometry LOD
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") "ROADWAY" - only works from the top

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")
:   LOD2: [String](String "String") - (Optional, default "FIRE") secondary [LOD](LOD "LOD") to look for intersection. See *LOD1* for possible values

Return Value:
:   [Array](Array "Array") of intersections in format [[intersectPosASL, surfaceNormal, intersectObj, parentObject, selectionNames, pathToBisurf], ...] where:

    * intersectPosASL: [PositionASL](PositionASL "PositionASL") - the actual position where line intersects surface
    * [surfaceNormal](surfaceNormal "surfaceNormal"): [Vector](Vector "Vector") - a normal to the intersected surface
    * intersectObject: [Object](Object "Object") - the object the surface belongs to (could be proxy object) - [objNull](objNull "objNull") if terrain
    * parentObject: [Object](Object "Object") - the object proxy object belongs to (not always the same as intersect object) - [objNull](objNull "objNull") if terrain
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [selectionNames](selectionNames "selectionNames"): [Array](Array "Array") of [Strings](String "String") - Names of the intersected selections (bones). Returns [] if there is no intersection with a selection.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") pathToBisurf: [String](String "String") - path to intersected surface properties (.bisurf) file. Returns "" if surface has no special properties. Terrain surface properties begin with #, and the surface properties are defined in CfgSurfaces. For example, if it returns #GdtVRsurface01, properties are defined in: <configFile> [>>](config_greater_greater_name) "CfgSurfaces" [>>](config_greater_greater_name) "GdtVRsurface01"

### Examples

Example 1:
:   [0.5, 0.5, <player>, <objNull>, <true>, "VIEW"] <call> BIS_fnc_getIntersectionsUnderCursor;

### Additional Information

See also:
:   [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_getIntersectionsUnderCursor&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_getIntersectionsUnderCursor&oldid=336299>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Geometry](offline_stub "Category:Function Group: Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")