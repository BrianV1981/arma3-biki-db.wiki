From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Detects whether position is within area **or** calculates distance to the nearest edge of trigger area by using optional params.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.58 [inArea](inArea "inArea") is available for an area check.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [area, position, returnDistance, includeFloorCeiling] call BIS_fnc_inTrigger

Parameters:
:   area: [Object](Object "Object"), [String](String "String"), [Location](Location "Location") or [Array](Array "Array")

    * [Object](Object "Object") - trigger
    * [String](String "String") - marker
    * [Location](Location "Location") - location
    * [Array](Array "Array") - in format [center, distance] or [center, [a, b, angle, rect]] or [center, [a, b, angle, rect, height]]
:   position: [Object](Object "Object") or [Array](Array "Array") - position to check (e.g. [player](player "player")) or [Position](Position "Position")
:   returnDistance: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to return distance to nearest edge of trigger area
:   includeFloorCeiling: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) to include trigger area floor and ceiling in calculation when calculating distance to nearest edge

Return Value:
:   * [Boolean](Boolean "Boolean") - [true](true "true") when position is in area, false if not
    * [Number](Number "Number") - (when *returnDistance* is [true](true "true")) - distance from closest border: negative distance - from inside, positive distance - from outside

### Examples

Example 1:
:   <private> _trigger [=](a___b) <createTrigger> ["EmptyDetector", <getPosATL> <player>];
    _trigger <setTriggerArea> [10, 10, 0, <false>];
    _inTrigger [=](a___b) [_trigger, <player>] <call> BIS_fnc_inTrigger; // _inTrigger = true

### Additional Information

See also:
:   [createTrigger](createTrigger "createTrigger") [createMarker](createMarker "createMarker") [setTriggerArea](setTriggerArea "setTriggerArea") [setMarkerSize](setMarkerSize "setMarkerSize") [triggerArea](triggerArea "triggerArea") [markerSize](markerSize "markerSize") [inArea](inArea "inArea") [inAreaArray](inAreaArray "inAreaArray") [BIS_fnc_getArea](BIS_fnc_getArea "BIS fnc getArea")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_inTrigger&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_inTrigger&oldid=369527>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")