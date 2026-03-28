From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Magnitude of a 3D vector.  

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") any count of numbers is valid.  
    Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14"), the argument had to be vector 3D, or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") 2D (With z coordinate defaulted to 0)

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vectorMagnitude vector

Parameters:
:   vector: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _size [=](a___b) vectorMagnitude [0,3,4]; // returns 5

Example 2:
:   _speed [=](a___b) vectorMagnitude <velocity> <player>; // return velocity of player in m/s
    _speed [=](a___b) (vectorMagnitude <velocity> <player>) [*](a___b) 3.6; // return velocity of player in km/h
    _speed [=](a___b) (vectorMagnitude <velocity> <player>) [*](a___b) 2.23694; // return velocity of player in mph

### Additional Information

See also:
:   [vectorAdd](vectorAdd "vectorAdd") [vectorDiff](vectorDiff "vectorDiff") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCos](vectorCos "vectorCos") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDistance](vectorDistance "vectorDistance") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorMagnitude&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 28 Jun, 2014

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5")
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22") Algorithm:

    Vector [=](a___b) [x,y,z];
    Result [=](a___b) <sqrt> ((x [^](a___b) 2) [+](_) (y [^](a___b) 2) [+](_) (z [^](a___b) 2));

    It is recommended to use vectorMagnitude instead of [BIS_fnc_magnitude](BIS_fnc_magnitude "BIS fnc magnitude").

Retrieved from "<https://community.bistudio.com/wiki?title=vectorMagnitude&oldid=373022>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")