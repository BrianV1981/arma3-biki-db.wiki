From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

Hover & click on the images for description

### Description

Description:
:   Returns normalised vector (unit vector, [vectorMagnitude](vectorMagnitude "vectorMagnitude") == 1) of given vector. If given vector is 0 result is a 0 vector as well.

    ⓘ

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") any count of numbers is valid
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") now supports [Vector2D](Vector2D "Vector2D") (z defaulted to 0)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26") command introduction, only works with [Vector3D](Vector3D "Vector3D")

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vectorNormalized vector

Parameters:
:   vector: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Array](Array "Array") format [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   vectorNormalized [12345,7890,38383]; // [0.300481,0.192045,0.934254]
    <vectorMagnitude> [0.300481,0.192045,0.934254]; // 1

### Additional Information

See also:
:   [vectorDiff](vectorDiff "vectorDiff") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDistance](vectorDistance "vectorDistance") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorFromTo](vectorFromTo "vectorFromTo") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorNormalized&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jul 19, 2014 - 15:13 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26") Algorithm:

    _vector [=](a___b) [x,y,z];
    _result [=](a___b) [x [/](a___b) (<sqrt> (x [^](a___b) 2 [+](_) y [^](a___b) 2 [+](_) z [^](a___b) 2)), y [/](a___b) (<sqrt> (x [^](a___b) 2 [+](_) y [^](a___b) 2 [+](_) z [^](a___b) 2)), z [/](a___b) (<sqrt> (x [^](a___b) 2 [+](_) y [^](a___b) 2 [+](_) z [^](a___b) 2))];

    In mathematics, a unit vector in a normed vector space is a vector whose length is 1.

Retrieved from "<https://community.bistudio.com/wiki?title=vectorNormalized&oldid=377909>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")