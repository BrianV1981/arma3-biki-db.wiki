From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Interpolates vector between the given *vectorFrom* and *vectorTo* value according to the given range value.

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vectorLinearConversion [rangeFrom, rangeTo, rangeValue, vectorFrom, vectorTo, clip]

Parameters:
:   rangeFrom: [Number](Number "Number") - start "from" range
:   rangeTo: [Number](Number "Number") - end "to" range
:   rangeValue: [Number](Number "Number") - variable range value
:   vectorFrom: [Vector3D](Vector3D "Vector3D") - start "from" vector
:   vectorTo: [Vector3D](Vector3D "Vector3D") - end "to" vector
:   clip: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), range value will be clipped to stay within "from" - "to" range

Return Value:
:   [Vector3D](Vector3D "Vector3D") - interpolated vector

### Examples

Example 1:
:   vectorLinearConversion [0, 1, 0.5, [0,0,0], [25,50,100], <false>]; // [12.5,25,50]

Example 2:
:   vectorLinearConversion [0, 1, 100, [0,0,0], [25,50,100], <true>]; // [25,50,100]

Example 3:
:   vectorLinearConversion [0, 1, 100, [0,0,0], [25,50,100], <false>]; // [2500,5000,10000]

### Additional Information

See also:
:   [linearConversion](linearConversion "linearConversion") [bezierInterpolation](bezierInterpolation "bezierInterpolation") [matrixMultiply](matrixMultiply "matrixMultiply") [matrixTranspose](matrixTranspose "matrixTranspose")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorLinearConversion&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=vectorLinearConversion&oldid=377894>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")