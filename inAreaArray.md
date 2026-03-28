From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Returns given list of [Objects](Object "Object") and/or [Positions](Position "Position") that are in the given area, area defined by a trigger, marker, location or array.

    ⚠

    By default all positions given as [Array](Array "Array") or as objects are treated as [PositionAGL](PositionAGL "PositionAGL"). Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") there is an option to force them to [PositionWorld](PositionWorld "PositionWorld") format.

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")[Markers](offline_stub "Category:Command Group: Markers")[Locations](offline_stub "Category:Command Group: Locations")[Positions](offline_stub "Category:Command Group: Positions")

### Syntax 1

Syntax:
:   positions inAreaArray area

Parameters:
:   positions: [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position")
:   area: [Object](Object "Object"), [Location](Location "Location") or [String](String "String") - the defined area:

    * [Object](Object "Object") - trigger
    * [Location](Location "Location") - location
    * [String](String "String") - marker name

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position")

### Syntax 2

Syntax:
:   positions inAreaArray [centre, a, b, angle, isRectangle, c, usePosWorld]

Parameters:
:   positions: [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position") - Places to check. [Positions](Position "Position") must be [PositionAGL](Position#PositionAGL "Position") if area is checked in 3D (see note in description)
:   centre: [Position2D](Position#Introduction "Position"), [PositionAGL](Position#PositionAGL "Position"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Object](Object "Object") or [Group](Group "Group")
:   a: [Number](Number "Number") - x axis (x / 2)
:   b: [Number](Number "Number") - y axis (y / 2)
:   angle: [Number](Number "Number") - (Optional, default 0) rotation angle
:   isRectangle: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") if rectangle, [false](false "false") if ellipse
:   c: [Number](Number "Number") - (Optional, default -1: unlimited) z axis (z / 2)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   usePosWorld: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) set to [true](true "true") to treat all positions as [PositionWorld](PositionWorld "PositionWorld")

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Syntax 3

Syntax:
:   positions inAreaArray [pos1, pos2, pos3,...]

Parameters:
:   positions: [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position") - places to check.
:   posN: [Position](Position "Position") - polygon vertices in 2d or 3d format (see [inPolygon](inPolygon "inPolygon"))

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position")

### Examples

Example 1:
:   <vehicles> inAreaArray myTrigger;

Example 2:
:   <allUnits> inAreaArray "myMarker";

Example 3:
:   <allPlayers> inAreaArray myLocation;

Example 4:
:   <allDead> inAreaArray [[100, 100, 0], 20, 30, 45, <false>, 10];

### Additional Information

See also:
:   [inAreaArrayIndexes](inAreaArrayIndexes "inAreaArrayIndexes") [inArea](inArea "inArea") [triggerArea](triggerArea "triggerArea")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inAreaArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Jun 11, 2017 - 21:33 (UTC)
:   The array you send the command can be filtered. For example:

    <vehicles> <select> { [_x](Magic_Variables#x) <isKindOf> "StaticWeapon" } inAreaArray "myMarker"

    Will return only the statics inside the given marker.

Retrieved from "<https://community.bistudio.com/wiki?title=inAreaArray&oldid=378040>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")