From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

Hover & click on the images for description

### Description

Description:
:   Returns indices of positions that are within the provided area.

    ⚠

    Unlike [inAreaArray](inAreaArray "inAreaArray"), all positions sent to this command are treated as [PositionASL](Position#PositionASL "Position") but the center as [PositionAGL](PositionAGL "PositionAGL").

    ⚠

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") this command is fully compatible with [inAreaArray](inAreaArray "inAreaArray"), i.e by default all positions given as [Array](Array "Array") or as objects are treated as [PositionAGL](PositionAGL "PositionAGL"). There is also an option to force them to [PositionWorld](PositionWorld "PositionWorld") format.

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")[Markers](offline_stub "Category:Command Group: Markers")[Locations](offline_stub "Category:Command Group: Locations")[Positions](offline_stub "Category:Command Group: Positions")[Groups](offline_stub "Category:Command Group: Groups")

### Syntax 1

Syntax:
:   positions inAreaArrayIndexes area

Parameters:
:   positions: [Array](Array "Array") of [Objects](Object "Object") and/or [Positions](Position "Position")
:   area: [Object](Object "Object"), [Location](Location "Location") or [String](String "String") - the defined area:

    * [Object](Object "Object") - trigger
    * [Location](Location "Location") - location
    * [String](String "String") - marker name

Return Value:
:   [Array](Array "Array"): [Numbers](Number "Number") - indexes of matched positions in positions array

### Syntax 2

Syntax:
:   positions inAreaArrayIndexes [centre, a, b, angle, isRectangle, c, usePosWorld]

Parameters:
:   positions: [Array](Array "Array") - [Objects](Object "Object") and/or [Positions](Position "Position") to check (see note in description)
:   centre: [Array](Array "Array") - [Position](Position "Position") [Object](Object "Object") or [Group](Group "Group") (see note in description)
:   a: [Number](Number "Number") - x axis (x / 2)
:   b: [Number](Number "Number") - y axis (y / 2)
:   angle: [Number](Number "Number") - (Optional, default 0) rotation angle
:   isRectangle: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") if rectangle, [false](false "false") if ellipse
:   c: [Number](Number "Number") - (Optional, default -1: unlimited) z axis (z / 2)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
:   usePosWorld: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) set to [true](true "true") to treat all positions as [PositionWorld](PositionWorld "PositionWorld")

Return Value:
:   [Array](Array "Array"): [Numbers](Number "Number") - indexes of matched positions in positions array

### Syntax 3

Syntax:
:   positions inAreaArrayIndexes [pos1, pos2, pos3,...]

Parameters:
:   positions: [Array](Array "Array") - [Objects](Object "Object") and/or [Positions](Position "Position") to check.
:   posN: [Position](Position "Position") - polygon vertices in 2d or 3d format (see [inPolygon](inPolygon "inPolygon"))

Return Value:
:   [Array](Array "Array"): [Numbers](Number "Number") - indexes of matched positions in positions array

### Examples

Example 1:
:   <private> _players [=](a___b) <call> <BIS_fnc_listPlayers>;
    <private> _indices [=](a___b) _players inAreaArrayIndexes _marker;
    {
    <private> _player [=](a___b) _players <select> [_x](Magic_Variables#x);
    ["You are in the marker!"] <remoteExec> ["hint", _player];
    } <forEach> _indices;

### Additional Information

See also:
:   [inAreaArray](inAreaArray "inAreaArray") [inArea](inArea "inArea") [triggerArea](triggerArea "triggerArea")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inAreaArrayIndexes&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=inAreaArrayIndexes&oldid=370140>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")