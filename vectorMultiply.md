From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Multiplies an array of numbers by a scalar or another array of numbers.  

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") any count of numbers is valid, if one array is larger than the other, the remaining elements are inserted without change.  
    Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14"), the first argument had to be vector 3D, or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") 2D (Which still returned 3D result, with z coordinate defaulted to 0)

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   numArray vectorMultiply multiplier

Parameters:
:   numArray: [Array](Array "Array") of [Numbers](Number "Number") - an array of any size to be multiplied with the multiplier
:   multiplier: [Number](Number "Number") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number")

### Examples

Example 1:
:   _newVector [=](a___b) [1,2,3] vectorMultiply 3; // returns [3,6,9]

Example 2:
:   [1,2,3,4] vectorMultiply [1,2,3,4]; // [1,4,9,16]
    [1,2,3,4] vectorMultiply 2; // [2,4,6,8]
    [1,2,3,4] vectorMultiply [2]; // [2,2,3,4]
    [2] vectorMultiply [1,2,3,4]; // [2,2,3,4]
    [1,2,3] vectorMultiply [1,2,3,4,5]; // [1,4,9,4,5]

Example 3:
:   <private> _eyePos [=](a___b) <eyePos> <player>;
    <private> _eyeDir [=](a___b) <getCameraViewDirection> <player>; // this is a normalized vector, i.e. its magnitude is 1
    <private> _100mFurther [=](a___b) _eyeDir vectorMultiply 100; // since _eyeDir is normalised (length = 1m), multiplying it by 100 means 100m in that direction
    <private> _lookPos [=](a___b) _eyePos <vectorAdd> _100mFurther; // the position where player is looking 100m ahead

Example 4:
:   // Override firing to throw the player towards where he's aiming
    <player> <allowDamage> <false>;
    <player> <addAction> ["", {
    <player> <setVelocity> ((<player> <weaponDirection> "") vectorMultiply 20);
    }, "", 0, <false>, <true>, "DefaultAction"];

### Additional Information

See also:
:   [vectorAdd](vectorAdd "vectorAdd") [vectorDiff](vectorDiff "vectorDiff") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [matrixMultiply](matrixMultiply "matrixMultiply")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vectorMultiply&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jun 28, 2014 - 08:21 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22") Algorithm:

    Vector [=](a___b) [x, y, z]; scalar [=](a___b) a;
    Result [=](a___b) [(x [*](a___b) a), (y [*](a___b) a), (z [*](a___b) a)];

    It is recommended to use vectorMultiply instead of [BIS_fnc_vectorMultiply](BIS_fnc_vectorMultiply "BIS fnc vectorMultiply").
    This is a very useful function, as it can be used with the velocity command to move an object from one position to another. (ie <vector1> to <vector2>) - ensure both positions are found using [getPosASL](getPosASL "getPosASL").

    _obj <setVelocity> (((<getPosASL> _target) <vectorDiff> (<getPosASL> _obj)) vectorMultiply 2);

Retrieved from "<https://community.bistudio.com/wiki?title=vectorMultiply&oldid=373016>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")