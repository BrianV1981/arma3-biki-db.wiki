From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Checks whether given position or object is inside given area. Use [inAreaArray](inAreaArray "inAreaArray") to check multiple positions/objects within area.

    ⚠

    By default all positions given as [Array](Array "Array") or as objects are treated as [PositionAGL](PositionAGL "PositionAGL"). Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") there is an option to force them to [PositionWorld](PositionWorld "PositionWorld") format.

    ⓘ

    This command also supports hexagon area which can be created from ellipse when both a and b are negative.
    Hexagon ellipses are also supported by both marker creation and [drawEllipse](drawEllipse "drawEllipse").

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")[Markers](offline_stub "Category:Command Group: Markers")[Locations](offline_stub "Category:Command Group: Locations")[Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   position inArea area

Parameters:
:   position: [Object](Object "Object") or [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") (must be [PositionAGL](Position#PositionAGL "Position") if area is checked in 3D)
:   area: [Object](Object "Object"), [String](String "String"), [Location](Location "Location")

    * [Object](Object "Object") - trigger
    * [String](String "String") - marker name
    * [Location](Location "Location") - location

Return Value:
:   [Boolean](Boolean "Boolean")

### Alternative Syntax

Syntax:
:   position inArea [center, a, b, angle, isRectangle, c, usePosWorld]

Parameters:
:   position: - [Object](Object "Object") and/or [Position](Position "Position") to check. [Position](Position "Position") must be [PositionAGL](Position#PositionAGL "Position") if area is checked in 3D (see note in description)
:   center: [Array](Array "Array") or [Object](Object "Object") - center of the area in format [Position2D](Position#Introduction "Position"), [Position3D](Position#Introduction "Position") (must be [PositionAGL](Position#PositionAGL "Position") if area is checked in 3D), [Object](Object "Object") or [Group](Group "Group")
:   a: [Number](Number "Number") - x axis (x / 2)
:   b: [Number](Number "Number") - y axis (y / 2)
:   angle: [Number](Number "Number") - (Optional since 2.20, Default: 0) rotation angle
:   isRectangle: [Boolean](Boolean "Boolean") - (Optional since 2.20, Default: false) [true](true "true") if rectangle, [false](false "false") if ellipse

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
:   c: [Number](Number "Number") - (Optional, default -1 (unlimited)) z axis (z / 2)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   usePosWorld: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) set to [true](true "true") to treat all positions as [PositionWorld](PositionWorld "PositionWorld")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _playerIsInside [=](a___b) <player> inArea _myTrigger;

Example 2:
:   _positionIsInside [=](a___b) _myPosition inArea [[100, 100, 0], 20, 30, 45, <false>];

### Additional Information

See also:
:   [inAreaArray](inAreaArray "inAreaArray") [triggerArea](triggerArea "triggerArea") [in](in "in") [inPolygon](inPolygon "inPolygon") [drawEllipse](drawEllipse "drawEllipse") [drawRectangle](drawRectangle "drawRectangle") [createTrigger](createTrigger "createTrigger") [createMarker](createMarker "createMarker") [createLocation](createLocation "createLocation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inArea&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=inArea&oldid=377541>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")