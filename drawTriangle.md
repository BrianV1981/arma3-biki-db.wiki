From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   [![drawTriangle.jpg](/wikidata/images/thumb/a/a3/drawTriangle.jpg/250px-drawTriangle.jpg)](offline_stub)

    Draws one to multiple triangles on the map.

    ⓘ

    When fill param is absent or is an empty string "", the triangle is drawn with lines of the color set in color param.
    In order to draw color-filled triangle of the same color as color param, set fill param to opaque white procedural texture"#(rgb,1,1,1)color(1,1,1,1)".

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   map drawTriangle [vertices, color, fill]

Parameters:
:   map: [Control](Control "Control") - map control
:   vertices: [Array](Array "Array") of [Positions](Position "Position") - triangle(s) vertices in multiple of 3, see [Example 1](#Example_1) - if [Position3D](Position#Introduction "Position") is provided for a vertex, its z value is ignored
:   color: [Color (RGBA)](Color "Color")
:   fill: [String](String "String") - (Optional, default "") fill texture file or [Procedural Textures](Procedural_Textures "Procedural Textures"). See note in description for more info.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler> ["Draw",
    {
    [_this](Magic_Variables#this) <select> 0 drawTriangle
    [
    [
    // triangle 1 start
    <player> <getRelPos> [100, 0],
    <player> <getRelPos> [100, -135],
    <player> <getRelPos> [100, 135]
    // triangle 1 end
    ],
    [1,0,0,0.5],
    "#(rgb,1,1,1)color(1,1,1,1)"
    ];
    }];

### Additional Information

See also:
:   [drawArrow](drawArrow "drawArrow") [drawEllipse](drawEllipse "drawEllipse") [drawIcon](drawIcon "drawIcon") [drawLine](drawLine "drawLine") [drawPolygon](drawPolygon "drawPolygon") [drawRectangle](drawRectangle "drawRectangle") [drawXPolygon](drawXPolygon "drawXPolygon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawTriangle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jul 16, 2017 - 15:36 (UTC)
:   Example [YouTube video](https://www.youtube.com/watch?v=gSiuLdUeq0M)
    Show text

    ctrl [=](a___b) <findDisplay> 12 <displayCtrl> 51;
    _ctrl <setVariable> ["data", [1, "#(rgb,1,1,1)color(1,1,1,1)", 1000, <position> <player>,
    {
    <params> ["_p", "_r", "_a", "_sr", "_ba"];
    _sr [=](a___b) _r [*](a___b) 0.382;
    _pb [=](a___b) _p <getPos> [_sr, _a [+](_) 180];
    [
    _p <getPos> [_r, _a], _p <getPos> [_sr, _a [+](_) 36], _p <getPos> [_sr, _a <-> 36],
    _pb, _p <getPos> [_r, _a <-> 72], _p <getPos> [_r, _a [+](_) 72],
    _p <getPos> [_r, _a <-> 144], _p <getPos> [_sr, _a <-> 108], _pb,
    _p <getPos> [_r, _a [+](_) 144], _p <getPos> [_sr, _a [+](_) 108], _pb
    ]
    }]];
    _ctrl <ctrlRemoveAllEventHandlers> "Draw";
    _ctrl <ctrlAddEventHandler> ["Draw",
    {
    _map [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _data [=](a___b) _map <getVariable> "data";
    _data <params> ["_i", "_fill", "_dist", "_pos", "_fn"];
    _data <set> [0, _i [+](_) 1];
    _size [=](a___b) _i [%](a___b) _dist;
    <if> (_size [==](a____b) 0) <then>
    {
    _data <set> [0, 1];
    _data <set> [1, ["#(rgb,1,1,1)color(1,1,1,1)", ""] <select> (<random> 1 [<](a_less_b) 0.3)];
    _data <set> [2, 250 [+](_) <round> <random> 750];
    };
    _alpha [=](a___b) <linearConversion> [_dist, 0, _dist <-> _size, 1, 0];
    _map <drawEllipse> [_pos, _size [*](a___b) 2, _size [*](a___b) 2, 0, [0,0,1,_alpha], _fill];
    _map drawTriangle [[_pos <getPos> [_size, <->_size], _size, _size] <call> _fn, [1,0,0,_alpha], _fill];
    _map drawTriangle [[_pos <getPos> [_size, <->_size [+](_) 120], _size, _size] <call> _fn, [0,1,0,_alpha], _fill];
    _map drawTriangle [[_pos <getPos> [_size, <->_size <-> 120], _size, _size] <call> _fn, [1,1,0,_alpha], _fill];
    }];
    <openMap> <true>;

    [↑ Back to spoiler's top](#bikisp69c1c292d603e)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 13, 2018 - 21:05 (UTC)
:   Drawing holes ([video](https://www.youtube.com/watch?v=XZRtXsBFLAg)):
    Show text

    t [=](a___b) <time>;
    i [=](a___b) 0;
    tex [=](a___b) "#(rgb,1,1,1)color(1,1,1,0.5)";
    col [=](a___b) [1,1,1,1];
    <findDisplay> 12 <displayCtrl> 51 <ctrlAddEventHandler> ["Draw",
    {
    <if> (<time> [>](a_greater_b) t) <then>
    {
    col [=](a___b) [<random> 1, <random> 1, <random> 1, 1];
    tex [=](a___b) [
    "\A3\ui_f\data\map\markerbrushes\vertical_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\bdiagonal_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\cross_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\diaggrid_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\fdiagonal_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\grid_ca.paa",
    "\A3\ui_f\data\map\markerbrushes\horizontal_ca.paa",
    "#(rgb,1,1,1)color(1,1,1,0.5)"
    ]
    <select> (i [%](a___b) 8);
    t [=](a___b) <time> [+](_) 0.5;
    i [=](a___b) i [+](_) 1;
    };
    [_this](Magic_Variables#this) <select> 0 drawTriangle
    [
    [
    [0,0],[100,500],[400,400],
    [0,0],[400,400],[500,100],
    [0,0],[500,100],[1000,0],
    [1000,0],[500,100],[600,400],
    [1000,0],[600,400],[900,500],
    [1000,0],[900,500],[1000,1000],
    [1000,1000],[900,500],[600,600],
    [1000,1000],[600,600],[500,900],
    [1000,1000],[500,900],[0,1000],
    [0,1000],[500,900],[400,600],
    [0,1000],[400,600],[100,500],
    [0,1000],[100,500],[0,0]
    ],
    col,
    tex
    ];
    [_this](Magic_Variables#this) <select> 0 <drawPolygon> [[[0,0,0],[0,1000,0],[1000,1000,0],[1000,0,0]], col];
    [_this](Magic_Variables#this) <select> 0 <drawPolygon> [[[100,500,0],[400,600,0],[500,900,0],[600,600,0],[900,500,0],[600,400,0],[500,100,0],[400,400,0]], col];
    }];
    <openMap> <true>;
    <mapAnimAdd> [0, 0.15, [500,500,0]];
    <mapAnimCommit>;

    [↑ Back to spoiler's top](#bikisp69c1c292da0a7)

Retrieved from "<https://community.bistudio.com/wiki?title=drawTriangle&oldid=377356>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")