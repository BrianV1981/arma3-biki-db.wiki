From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Cross product of two 3D vectors.
      
    In layman's terms, if you have a polygon (surface) defined by 3 points, you can find a normal to it (just like terrain [surfaceNormal](surfaceNormal "surfaceNormal")). To invert direction of the normal, swap arguments around.

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vector1 vectorCrossProduct vector2

Parameters:
:   vector1: [Array](Array "Array") - in form [x, y, z] or 2D (since Arma 3 v2.00, z coordinate is defaulted to 0)
:   vector2: [Array](Array "Array") - in form [x, y, z] or 2D (since Arma 3 v2.00, z coordinate is defaulted to 0)

Return Value:
:   [Array](Array "Array") - vector [x, y, z]
      
      
    [![crossProduct.jpg](/wikidata/images/thumb/4/49/crossProduct.jpg/300px-crossProduct.jpg)](offline_stub)

### Examples

Example 1:
:   _vector [=](a___b) [1,1,1] vectorCrossProduct [2,2,2];

Example 2:
:   _vectorUp [=](a___b) [0,1,0] vectorCrossProduct [-1,0,0]; //[0,-0,1]

Example 3:
:   _vectorSide [=](a___b) (<vectorDir> <player>) vectorCrossProduct (<vectorUp> <player>);

### Additional Information

See also:
:   [vectorAdd](vectorAdd "vectorAdd") [vectorDiff](vectorDiff "vectorDiff") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDistance](vectorDistance "vectorDistance") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorCrossProduct&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jun 28, 2014 - 09:12 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")Algorithm:

    Vector1 [=](a___b) [x1,y1,z1]; Vector2 [=](a___b) [x2,y2,z2];
    Result [=](a___b) [(y1 [*](a___b) z2) <-> (z1 [*](a___b) y2),(z1 [*](a___b) x2) <-> (x1 [*](a___b) z2),(x1 [*](a___b) y2) <-> (y1 [*](a___b) x2)];

    It is recommended to use vectorCrossProduct instead of [BIS_fnc_crossProduct](BIS_fnc_crossProduct "BIS fnc crossProduct").

Retrieved from "<https://community.bistudio.com/wiki?title=vectorCrossProduct&oldid=369222>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")