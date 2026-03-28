From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Returns [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between two points.

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   point1 vectorDistance point2

Parameters:
:   point1: [Position3D](Position#Introduction "Position") or [Position2D](Position#Introduction "Position") - (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"), z coordinate is defaulted to 0)
:   point2: [Position3D](Position#Introduction "Position") or [Position2D](Position#Introduction "Position") - (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"), z coordinate is defaulted to 0)

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _euclideanDist [=](a___b) <getPosASL> <player> vectorDistance [0,0,0];

Example 2:
:   (<getPosASL> _a) vectorDistance (<getPosASL> _b);
    // same as
    (<getPosATL> _a) <distance> (<getPosATL> _b);

### Additional Information

See also:
:   [vectorAdd](vectorAdd "vectorAdd") [vectorDiff](vectorDiff "vectorDiff") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [distance](distance "distance") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo") [distance2D](distance2D "distance2D") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorDistance&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 28 Jun, 2014

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5")
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22") Algorithm:

    Vector1 [=](a___b) [x1,y1,z1];
    Vector2 [=](a___b) [x2,y2,z2];
    Result [=](a___b) <sqrt> ((x2 <-> x1) [^](a___b) 2 [+](_) (y2 <-> y1) [^](a___b) 2 [+](_) (z2 <-> z1) [^](a___b) 2);

Retrieved from "<https://community.bistudio.com/wiki?title=vectorDistance&oldid=369374>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")