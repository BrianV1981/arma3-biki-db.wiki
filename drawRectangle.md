From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Draws a rectangle on the map.  
     [![drawRectangle.jpg](/wikidata/images/thumb/2/26/drawRectangle.jpg/250px-drawRectangle.jpg)](offline_stub)

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   map drawRectangle [centre, halfWidth, halfHeight, angle, color, fill, alignWithMap]

Parameters:
:   map: [Control](Control "Control")
:   centre: [Object](Object "Object") or [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - rectangle's centre
:   halfWidth: [Number](Number "Number") - 1/2 width of rectangle in meters
:   halfHeight: [Number](Number "Number") - 1/2 height of rectangle in meters
:   angle: [Number](Number "Number") - angle of rotation in degrees
:   color: [Color (RGBA)](Color "Color") - line color
:   fill: [String](String "String") - fill texture file or [Procedural Textures](Procedural_Textures "Procedural Textures"). Note that the file texture will not rotate with rectangle, use [drawIcon](drawIcon "drawIcon") for that. If fill texture is not empty, set line color to white [1,1,1,1]

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   alignWithMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) - when [false](false "false") the shape will not follow map rotation.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _ctrl drawRectangle [
    <getPos> <player>,
    20,
    20,
    <getDir> <player>,
    [0,0,1,1],
    ""
    ];

Example 2:
:   _ctrl drawRectangle [
    <player>,
    10,
    20,
    <getDir> <player>,
    [1,1,1,1],
    "#(rgb,8,8,3)color(1,0,0,1)"
    ];

### Additional Information

See also:
:   [drawArrow](drawArrow "drawArrow") [drawEllipse](drawEllipse "drawEllipse") [drawIcon](drawIcon "drawIcon") [drawLine](drawLine "drawLine") [drawPolygon](drawPolygon "drawPolygon") [drawTriangle](drawTriangle "drawTriangle") [drawXPolygon](drawXPolygon "drawXPolygon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawRectangle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Mar 23, 2014 - 00:21 (UTC)
:   Map example:

    (<findDisplay> 12 <displayCtrl> 51) <ctrlAddEventHandler> ["Draw",{
    ([_this](Magic_Variables#this) <select> 0) drawRectangle [
    <getPos> <player>,
    20,
    20,
    <getDir> <player>,
    [0,0,1,1],
    ""
    ];
    }];

    Be careful when using this command. Unlike map markers, the draw commands can decrease your framerate.

Retrieved from "<https://community.bistudio.com/wiki?title=drawRectangle&oldid=377559>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")