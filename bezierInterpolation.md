From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Gets interpolated value based on [Bézier curve](https://en.wikipedia.org/wiki/Bézier_curve) with given control points (progress value is 0...1 for a curve that starts at pos0 and finishes at posN)   
    [![bezierInterpolation2.jpg](/wikidata/images/thumb/0/06/bezierInterpolation2.jpg/400px-bezierInterpolation2.jpg)](offline_stub)

Groups:
:   [Math](offline_stub "Category:Command Group: Math")

### Syntax

Syntax:
:   progress bezierInterpolation positions

Parameters:
:   progress: [Number](Number "Number") - interpolation value
:   positions: [Array](Array "Array") of [Position3D](Position#Introduction "Position")

Return Value:
:   [Position3D](Position#Introduction "Position") - based on progress value

### Examples

Example 1:
:   Quick demonstration that spawns some spheres around player object:

    <for> "_i" <from> 0 <to> 1 <step> 0.05 <do> {
    <createVehicle> ["Sign_Sphere10cm_F", (_i bezierInterpolation [
    <player> <modelToWorld> [0,0,0],
    <player> <modelToWorld> [0,2,2],
    <player> <modelToWorld> [2,0,2],
    <player> <modelToWorld> [0,0,4]
    ]), [], 0, "CAN_COLLIDE"];
    };

Example 2:
:   Create a map marker curve from 4 control points with overlap (progress is -0.5...1.5 instead of 0...1):

    <private> _controlPoints [=](a___b) [[100,-90], [200,-30], [150,60], [100,90]] <apply> { <player> <getRelPos> [_x](Magic_Variables#x) };
    {
    <private> _marker [=](a___b) <createMarkerLocal> [<str> [_x](Magic_Variables#x), [_x](Magic_Variables#x)];
    _marker <setMarkerTypeLocal> "mil_objective";
    _marker <setMarkerTextLocal> ("P" [+](_) <str> [_forEachIndex](Magic_Variables#forEachIndex));
    }
    <forEach> _controlPoints;
    <for> "_i" <from> -0.5 <to> 1.5 <step> 0.01 <do>
    {
    <private> _marker [=](a___b) <createMarkerLocal> [<str> _i, _i bezierInterpolation _controlPoints];
    _marker <setMarkerTypeLocal> "mil_dot";
    };
    <openMap> <true>;

### Additional Information

See also:
:   [linearConversion](linearConversion "linearConversion") [vectorLinearConversion](vectorLinearConversion "vectorLinearConversion")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=bezierInterpolation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=bezierInterpolation&oldid=377844>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")