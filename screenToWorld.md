From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the position on landscape ([PositionAGL](Position#PositionAGL "Position")) corresponding to the given point on screen (in UI coordinates).

    ⓘ

    This command performs an intersection with the ground/water surface, from the camera position along the [screenToWorldDirection](screenToWorldDirection "screenToWorldDirection") vector up to viewDistance for terrain intersection and 2 * viewDistance for water intersection. In other words, it is similar to doing:

    <private> _p1 [=](a___b) <AGLToASL> <positionCameraToWorld> [0, 0, 0]; // camera position ASL
    <private> _vector [=](a___b) <screenToWorldDirection> _screenPos; // "aim" vector
    <private> _p2 [=](a___b) _p1 <vectorAdd> (_vector <vectorMultiply> <viewDistance> [*](a___b) 2); // the ray does not go beyond 2 * view distance
    <ASLToAGL> <terrainIntersectAtASL> [_p1, _p2]

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   screenToWorld screen

Parameters:
:   screen: [Array](Array "Array") with [x, y] - screen position, see [SafeZone](SafeZone "SafeZone") for more information

    * x: [Number](Number "Number")
    * y: [Number](Number "Number")

Return Value:
:   [PositionAGL](Position#PositionAGL "Position"), world position on surface [x, y, 0]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   camera screenToWorld position

Parameters:
:   camera: [Object](Object "Object") - camera object
:   screen: [Array](Array "Array") with [x, y] - screen position, see [SafeZone](SafeZone "SafeZone") for more information

    * x: [Number](Number "Number")
    * y: [Number](Number "Number")

Return Value:
:   [PositionAGL](Position#PositionAGL "Position"), world position on surface [x,y,0]

### Examples

Example 1:
:   <private> _wPos [=](a___b) screenToWorld [0.5, 0.5];

Example 2:
:   <private> _wPos [=](a___b) _myCamera screenToWorld [0.5, 0.5]; // since Arma 3 2.18

### Additional Information

See also:
:   [SafeZone](SafeZone "SafeZone") [worldToScreen](worldToScreen "worldToScreen") [screenToWorldDirection](screenToWorldDirection "screenToWorldDirection")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=screenToWorld&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=screenToWorld&oldid=377892>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")