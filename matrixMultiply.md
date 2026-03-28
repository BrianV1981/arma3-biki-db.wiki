From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   [![matrixMultiply.jpg](/wikidata/images/thumb/b/b6/matrixMultiply.jpg/600px-matrixMultiply.jpg)](offline_stub)

    Returns resulting matrix from the [multiplication](https://en.wikipedia.org/wiki/Matrix_multiplication) of two matrices. First matrix must be of the size n × **k**, while the second must be of the size **k** × m, i.e columns matrix1 == rows matrix2. The resulting matrix will be of the size n × m. If the shapes do not match, empty array [] will be returned.

Groups:
:   [Math](offline_stub "Category:Command Group: Math")[Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   matrix1 matrixMultiply matrix2

Parameters:
:   matrix1: [Array](Array "Array") of [Array](Array "Array") of [Numbers](Number "Number") - matrix of the size n*(rows)* × k*(columns)*
:   matrix2: [Array](Array "Array") of [Array](Array "Array") of [Numbers](Number "Number") - matrix of the size k*(rows)* × m*(columns)*

Return Value:
:   [Array](Array "Array") of [Array](Array "Array") of [Numbers](Number "Number") - resulting matrix of the size n*(rows)* × m*(columns)*

### Examples

Example 1:
:   [
    [2],
    [2]
    ]
    matrixMultiply
    [
    [3]
    ]
    /* returns
    [
    [6],
    [6]
    ] */

Example 2:
:   [
    [-1,0,0],
    [0,-1,0]
    ]
    matrixMultiply
    [
    [1,2],
    [3,1],
    [2,3]
    ]
    /* returns
    [
    [-1,-2],
    [-3,-1]
    ] */

### Additional Information

See also:
:   [matrixTranspose](matrixTranspose "matrixTranspose") [vectorAdd](vectorAdd "vectorAdd") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDistance](vectorDistance "vectorDistance") [vectorLinearConversion](vectorLinearConversion "vectorLinearConversion") [vectorCos](vectorCos "vectorCos") [vectorFromTo](vectorFromTo "vectorFromTo") [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") [vectorWorldToModel](vectorWorldToModel "vectorWorldToModel") [BIS_fnc_transformVectorDirAndUp](BIS_fnc_transformVectorDirAndUp "BIS fnc transformVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=matrixMultiply&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[oOKexOo](offline_stub "User:OOKexOo") - [c](offline_stub "Special:Contributions/oOKexOo")
:   Posted on Jun 30, 2019 - 03:53 (UTC)
:   Note that this command won't automatically transform a 1D array into a column vector

    [[-1,0,0],[0,-1,0],[0,0,-1]] matrixMultiply [1,2,3] // wrong, syntax error
    [[-1,0,0],[0,-1,0],[0,0,-1]] matrixMultiply [[1,2,3]] // wrong, will return []
    [[-1,0,0],[0,-1,0],[0,0,-1]] matrixMultiply [[1], [2], [3]] // correct, will return [[-1], [-2], [-3]]

Retrieved from "<https://community.bistudio.com/wiki?title=matrixMultiply&oldid=364807>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")