From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Rotates the vector around the given axis by the given angle

Execution:
:   [call](call "call")

Groups:
:   [Vectors](offline_stub "Category:Function Group: Vectors")

### Syntax

Syntax:
:   [vector, angle, axis] call BIS_fnc_rotateVector3D

Parameters:
:   vector: [Array](Array "Array") in format [Vector3D](Vector3D "Vector3D")
:   angle: [Number](Number "Number") - given angle (taken in the opposite direction to the one defined by the [right hand rule](https://en.wikipedia.org/wiki/Right-hand_rule))
:   axis: [Number](Number "Number") - rotation axis:

    * 0 - **X** axis
    * 1 - **Y** axis
    * 2 - **Z** axis

Return Value:
:   [Array](Array "Array") - rotated vector in format [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   [<vectorDir> <player>, 90, 2] <call> BIS_fnc_rotateVector3D;

### Additional Information

See also:
:   [BIS_fnc_transformVectorDirAndUp](BIS_fnc_transformVectorDirAndUp "BIS fnc transformVectorDirAndUp") [BIS_fnc_rotateVector2D](BIS_fnc_rotateVector2D "BIS fnc rotateVector2D")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_rotateVector3D&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_rotateVector3D&oldid=338142>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Vectors](offline_stub "Category:Function Group: Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")