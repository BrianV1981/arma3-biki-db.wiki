From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")

Hover & click on the images for description

### Description

Description:
:   Draws a static arrow (outline or color filled) on map. See [Example 4](#Example_4) for arrow removal.

    ⓘ

    Note that the order in which arrows are added to map is reversed, the last added arrow will appear under the first added arrow

Execution:
:   [call](call "call")

Groups:
:   [Map and Markers](offline_stub "Category:Function Group: Map and Markers")

### Syntax

Syntax:
:   [from, to, color, pars, fill, map] call BIS_fnc_drawArrow

Parameters:
:   from: [Array](Array "Array") - arrow start position in format [x,y] or [x,y,z]
:   to: [Array](Array "Array") - arrow end position in format [x,y] or [x,y,z]
:   color: [Array](Array "Array") format [Color (RGBA)](Color "Color") - (Optional, default [1,1,1,1]) arrow line or fill color
:   pars: [Array](Array "Array") - (Optional) arrow geometry details in format [arrowThickness, arrowHeadLengthCoef, arrowHeadWidthCoef], where:

    * arrowThickness: [Number](Number "Number") - (Optional, default 10) arrow thickness in meters
    * arrowHeadLengthCoef: [Number](Number "Number") - (Optional, default 1/3) arrow head length compared to the total length of the arrow
    * arrowHeadWidthCoef: [Number](Number "Number") - (Optional, default 2) arrow head width compared to the arrow thickness
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") arrowBaseWidthCoef: [Number](Number "Number") - (Optional, default 1) arrow base width compared to the arrow thickness
:   fill: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to draw color filled arrow, [false](false "false") to draw outline
:   map: [Control](Control "Control") - (Optional, default [display](findDisplay "findDisplay") 12 [displayCtrl](displayCtrl "displayCtrl") 51) map control

Return Value:
:   [Array](Array "Array") - arrow reference for removal in format [idd, idc, ehId] or empty array [] on removal operation
      
      
    [![fnc drawArrow.jpg](/wikidata/images/thumb/9/95/fnc_drawArrow.jpg/448px-fnc_drawArrow.jpg)](offline_stub) [![BIS fnc drawArrow2.jpg](/wikidata/images/thumb/c/c0/BIS_fnc_drawArrow2.jpg/400px-BIS_fnc_drawArrow2.jpg)](offline_stub)

### Examples

Example 1:
:   Draw a semi-transparent, blue arrow with default geometry:

    myArrow1 [=](a___b) [_pos1, _pos2, [0,0,1,0.5]] <call> BIS_fnc_drawArrow;

Example 2:
:   Draw a wide, green arrow outline:

    myArrow2 [=](a___b) [_pos1, _pos2, [0,1,0,1], [20], <false>] <call> BIS_fnc_drawArrow;

Example 3:
:   Draw a thin, red arrow with custom head geometry:

    myArrow3 [=](a___b) [_pos1, _pos2, [1,0,0,1], [1,1[/](a___b)5,5]] <call> BIS_fnc_drawArrow;

Example 4:
:   Remove the arrow created in [Example 3](#Example_3):

    myArrow3 <call> BIS_fnc_drawArrow;

Example 5:
:   myArrow1 [=](a___b) [[100,400,0], [200,500,0], [1,0,0,1], [20], <true>] <call> BIS_fnc_drawArrow;
    myArrow2 [=](a___b) [[400,700,0], [300,600,0], [0,1,0,1], [20, 1[/](a___b)3, 2, 2], <true>] <call> BIS_fnc_drawArrow;
    myArrow3 [=](a___b) [[600,700,0], [400,900,0], [0,0,1,1], [20, 1[/](a___b)3, 2, 0.5], <true>] <call> BIS_fnc_drawArrow;
    myArrow4 [=](a___b) [[100,100,0], [200,200,0], [0,0,0,1], [20], <false>] <call> BIS_fnc_drawArrow;
    myArrow5 [=](a___b) [[400,400,0], [300,300,0], [1,1,1,1], [20, 1[/](a___b)3, 2, 2], <false>] <call> BIS_fnc_drawArrow;
    myArrow6 [=](a___b) [[600,400,0], [400,600,0], [0,1,1,1], [20, 1[/](a___b)3, 2, 0.5], <false>] <call> BIS_fnc_drawArrow;

### Additional Information

See also:
:   [drawArrow](drawArrow "drawArrow")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_drawArrow&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_drawArrow&oldid=352164>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Map and Markers](offline_stub "Category:Function Group: Map and Markers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")