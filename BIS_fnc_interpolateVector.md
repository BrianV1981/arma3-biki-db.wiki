From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Interpolates vector to target, scaled by distance.
    Starts very fast and smoothes out.

Execution:
:   [call](call "call")

Groups:
:   [Interpolation](offline_stub "Category:Function Group: Interpolation")[Vectors](offline_stub "Category:Function Group: Vectors")

### Syntax

Syntax:
:   [currentValue, targetValue, delta, interpSpeed] call BIS_fnc_interpolateVector

Parameters:
:   currentValue: [Array](Array "Array") - the current value
:   targetValue: [Array](Array "Array") - the target value
:   delta: [Number](Number "Number") - (Optional, default 0) the delta time
:   interpSpeed: [Number](Number "Number") - (Optional, default 0) the interpolation speed

Return Value:
:   [Array](Array "Array") - the interpolated value

### Examples

Example 1:
:   [[1,1,1], [20,20,20], 0.2, 0.1] <call> BIS_fnc_interpolateVector;

### Additional Information

See also:
:   [BIS_fnc_interpolateConstant](BIS_fnc_interpolateConstant "BIS fnc interpolateConstant") [BIS_fnc_interpolate](BIS_fnc_interpolate "BIS fnc interpolate") [BIS_fnc_interpolateVectorConstant](BIS_fnc_interpolateVectorConstant "BIS fnc interpolateVectorConstant")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_interpolateVector&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_interpolateVector&oldid=349263>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interpolation](offline_stub "Category:Function Group: Interpolation")
* [Function Group: Vectors](offline_stub "Category:Function Group: Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")