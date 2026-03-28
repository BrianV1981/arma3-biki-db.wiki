From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

Hover & click on the images for description

### Description

Description:
:   Draws an N sided polygon on the map.

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   map drawXPolygon [n, centre, a, b, angle, color, fill, alignWithMap]

Parameters:
:   map: [Control](Control "Control")
:   n: [Number](Number "Number") - number of sides 3..720
:   centre: [Object](Object "Object") or [Position2D](Position#Introduction "Position"), [Position3D](Position#Introduction "Position") - ellipse's centre
:   a: [Number](Number "Number") - horizontal (x) radius
:   b: [Number](Number "Number") - vertical (y) radius
:   angle: [Number](Number "Number") - angle of rotation in degrees
:   color: [Color (RGBA)](Color "Color") - line color
:   fill: [String](String "String") - fill texture file or [Procedural Textures](Procedural_Textures "Procedural Textures"). Note that the file texture will not rotate with polygon, use [drawIcon](drawIcon "drawIcon") for that. If fill texture is not empty, set line color to white [1,1,1,1]
:   alignWithMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) - when [false](false "false") the shape will not follow map rotation.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler> ["Draw",
    {
    [_this](Magic_Variables#this) <select> 0 drawXPolygon [
    5, <player>, 50, 10, 0, [1, 0, 0, 1], ""
    ];
    [_this](Magic_Variables#this) <select> 0 drawXPolygon [
    3, <player>, 10, 50, 0, [1, 1, 1, 1], "#(rgb,8,8,3)color(1,0.6,0,1)"
    ];
    [_this](Magic_Variables#this) <select> 0 drawXPolygon [
    12, <player>, 10, 10, 90, [0, 0, 1, 1], ""
    ];
    }];

### Additional Information

See also:
:   [drawArrow](drawArrow "drawArrow") [drawIcon](drawIcon "drawIcon") [drawLine](drawLine "drawLine") [drawRectangle](drawRectangle "drawRectangle") [drawPolygon](drawPolygon "drawPolygon") [drawTriangle](drawTriangle "drawTriangle") [drawEllipse](drawEllipse "drawEllipse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawXPolygon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=drawXPolygon&oldid=377556>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")