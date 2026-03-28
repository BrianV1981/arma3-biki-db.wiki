From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")

Hover & click on the images for description

### Description

Description:
:   Returns random 2D position inside the intersection of two circles. [-1,-1] is returned if the circles do not intersect.

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")[Geometry](offline_stub "Category:Function Group: Geometry")

### Syntax

Syntax:
:   [firstCircle, secondCircle, positioning1, positioning2] call BIS_fnc_randomPosIntersection

Parameters:
:   firstCircle: [Object](Object "Object"), [String](String "String") or [Array](Array "Array") - first circle. Can be a trigger, a marker or an array in form

    * 0: [Array](Array "Array") - circleCenter
      + 0: [Number](Number "Number") - coordinate X
      + 1: [Number](Number "Number") - coordinate Y
    * 1: [Number](Number "Number") - radius
:   secondCircle: [Object](Object "Object"), [String](String "String") or [Array](Array "Array") - second circle. Same as above.
:   positioning1: [Number](Number "Number") - (Optional, default -1) if a value between 0 and 1 is passed (0 and 1 included), then a gaussian distribution is used. This will influence the random position along the axis which connects the two circles' centers. A lower value means the position will be close to the first circle
:   positioning2: [Number](Number "Number") - (Optional, default -1) if a value between 0 and 1 is passed (0 and 1 included), then a gaussian distribution is used. This will influence the random position along the axis perpendicular to the axis which connects the two circles' centers

Return Value:
:   [Array](Array "Array") - 2D Position

### Examples

Example 1:
:   [trigger1, trigger2, 0.75, 0.75] <call> BIS_fnc_randomPosIntersection;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_randomPosIntersection&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_randomPosIntersection&oldid=349156>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")
* [Function Group: Geometry](offline_stub "Category:Function Group: Geometry")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")