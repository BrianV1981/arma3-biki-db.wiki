From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Adds two arrays of numbers. Replaces [BIS_fnc_vectorAdd](BIS_fnc_vectorAdd "BIS fnc vectorAdd").  

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") any count of numbers is valid, if one array is larger than the other, the remaining elements are inserted without change.  
    Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14"), the first argument had to be vector 3D, or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") 2D (Which still returned 3D result, with z coordinate defaulted to 0)

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vector1 vectorAdd vector2

Parameters:
:   vector1: [Array](Array "Array") of [Numbers](Number "Number") of any size
:   vector2: [Array](Array "Array") of [Numbers](Number "Number") of any size

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number")

### Examples

Example 1:
:   <hint> <str> (<velocity> unit1 vectorAdd <velocity> unit2);

Example 2:
:   [5, 10, 5] vectorAdd [5, 5, 10]; // returns [10, 15, 15]

Example 3:
:   [0, 0] vectorAdd [1, -2]; // returns [1, -2]

Example 4:
:   [1, 2, 3, 4, 5, 6] vectorAdd [10, 10, 10]; // returns [11, 12, 13, 4, 5, 6]

Example 5:
:   [1, 2, 3] vectorAdd [1, 2, 3]; // [2, 4, 6]
    [1, 2, 3] vectorAdd [1, 2]; // [2, 4, 3]
    [1, 2] vectorAdd [1, 2, 3]; // [2, 4, 3]
    [1, 2] vectorAdd [1, 2]; // [2, 4]

### Additional Information

See also:
:   [vectorDiff](vectorDiff "vectorDiff") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDistance](vectorDistance "vectorDistance") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorAdd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Nov 02, 2023 - 17:40 (UTC)
:   // between [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") and [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14"):
    [1, 2] vectorAdd [1, 2]; // [2, 4, 0]

Retrieved from "<https://community.bistudio.com/wiki?title=vectorAdd&oldid=377117>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")