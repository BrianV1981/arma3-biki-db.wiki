From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Decodes a single scalar into array of unique binary flags (zeroes or ones).

    ⓘ

    The maximal decodable number is **16777215** (224 - 1).

Execution:
:   [call](call "call")

Groups:
:   [Bitwise](offline_stub "Category:Function Group: Bitwise")

### Syntax

Syntax:
:   [value, size] call BIS_fnc_decodeFlags2

Parameters:
:   value: [Number](Number "Number") - (Optional, default 0) the value to be converted
:   size: [Number](Number "Number") - (Optional, default 1) wanted array size

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - "boolean" flags where 0 = false and 1 = true

### Examples

Example 1:
:   <private> _result [=](a___b) 13 <call> BIS_fnc_decodeFlags2; // returns [1,0,1,1]

Example 2:
:   <private> _result [=](a___b) [13, 8] <call> BIS_fnc_decodeFlags2; // returns [1,0,1,1,0,0,0,0]

### Additional Information

See also:
:   [BIS_fnc_encodeFlags](BIS_fnc_encodeFlags "BIS fnc encodeFlags") [BIS_fnc_encodeFlags2](BIS_fnc_encodeFlags2 "BIS fnc encodeFlags2") [BIS_fnc_encodeFlags4](BIS_fnc_encodeFlags4 "BIS fnc encodeFlags4") [BIS_fnc_encodeFlags8](BIS_fnc_encodeFlags8 "BIS fnc encodeFlags8")
    [BIS_fnc_decodeFlags](BIS_fnc_decodeFlags "BIS fnc decodeFlags") [BIS_fnc_decodeFlags4](BIS_fnc_decodeFlags4 "BIS fnc decodeFlags4") [BIS_fnc_decodeFlags8](BIS_fnc_decodeFlags8 "BIS fnc decodeFlags8")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_decodeFlags2&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_decodeFlags2&oldid=327243>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Bitwise](offline_stub "Category:Function Group: Bitwise")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")