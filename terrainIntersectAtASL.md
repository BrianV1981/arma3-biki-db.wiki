From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

Hover & click on the images for description

### Description

Description:
:   Checks for intersection of terrain between two ASL positions. Same as [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") but returns the intersection ASL position.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   terrainIntersectAtASL [start, end]

Parameters:
:   start: [PositionASL](Position#PositionASL "Position") - start position
:   end: [PositionASL](Position#PositionASL "Position") - end position

Return Value:
:   [PositionASL](Position#PositionASL "Position") - intersect position

### Examples

Example 1:
:   _posASL [=](a___b) terrainIntersectAtASL [<eyePos> <player>, <getPosASL> chopper];

### Additional Information

See also:
:   [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [intersect](intersect "intersect") [lineIntersects](lineIntersects "lineIntersects") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [terrainIntersect](terrainIntersect "terrainIntersect") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=terrainIntersectAtASL&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Dec 10, 2023 - 08:55 (UTC)
:   This command will tell you that it finds an intersect if either of argument position is under the sea eg [0,0,-10] even if there is no clear intersection with a terrain surface between them.

Retrieved from "<https://community.bistudio.com/wiki?title=terrainIntersectAtASL&oldid=377440>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")