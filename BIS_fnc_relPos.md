From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a position that is a specified distance and compass direction from the passed position or object.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In Arma 3 use [getPos](getPos "getPos")' [alternative syntax](getPos#Syntax_3 "getPos") instead.

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")[Geometry](offline_stub "Category:Function Group: Geometry")

### Syntax

Syntax:
:   [origin, distance, direction] call BIS_fnc_relPos

Parameters:
:   origin: [Object](Object "Object") or [Position](Position "Position") - object or position which should be used as initial point.
:   distance: [Number](Number "Number") - distance from initial point
:   direction: [Number](Number "Number") - direction from the intial position

Return Value:
:   [Position](Position "Position")

### Examples

Example 1:
:   [[0,0,0], 1000, 50] <call> BIS_fnc_relPos; // [766.044,642.788,0]

### Additional Information

See also:
:   [getPos](getPos "getPos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_relPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lawman Actual](offline_stub "User:Lawman Actual (page does not exist)") - [c](offline_stub "Special:Contributions/Lawman Actual")
:   Posted on Jan 07, 2016 - 19:26 (UTC)
:   The function appears to work in two dimensions, and as such can be used to find the position of a target relative to the player if bearing and distance are known.
    However, if there is a significant change in elevation between yourself and the target, the distance registered on a rangefinder (which is measuring in a 3-dimensional straight line) will always be larger than the two-dimensional value required for BIS_fnc_relPos and as such air-strikes and ordnance called in using such a function can miss by several hundred metres in extreme cases.
    Currently searching for a method which incorporates the azimuth of the rangefinder in calculation.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_relPos&oldid=327958>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")
* [Function Group: Geometry](offline_stub "Category:Function Group: Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")