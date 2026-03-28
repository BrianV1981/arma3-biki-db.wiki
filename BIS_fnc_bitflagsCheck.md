From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Checks if one or more flags are set in the given flagset, represented with decimal or hexadecimal number  
    (Hexadecimal number representation is simply auto-converted into decimal by the engine)  
    In other words, it simply performs a [bitwise AND (&)](BIS_fnc_bitwiseAND "BIS fnc bitwiseAND") operation on the two numbers: flags & flagset > 0  
    To check which flags are present in given flagset use [BIS_fnc_bitflagsToArray](BIS_fnc_bitflagsToArray "BIS fnc bitflagsToArray")

Execution:
:   [call](call "call")

Problems:
:   Due to various limitations of the Real Virtuality engine this function is intended to work with unsigned 24 bit integers only. This means that the supported range is 2^0...2^24 (1..16777216).

Groups:
:   [Bitwise](offline_stub "Category:Function Group: Bitwise")

### Syntax

Syntax:
:   [flagset, flag] call BIS_fnc_bitflagsCheck

Parameters:
:   flagset: [Number](Number "Number") - flagset
:   flag: [Number](Number "Number") - one or more flags to check

Return Value:
:   [Boolean](Boolean "Boolean")

    * [true](true "true"): one or more flags are set in given flagset
    * [false](false "false"): no given flag or flags are set in the given flagset

### Examples

Example 1:
:   [2 [+](_) 4 [+](_) 8, 8] <call> BIS_fnc_bitflagsCheck; // true
    [2 [+](_) 4 [+](_) 8, 2 [+](_) 32] <call> BIS_fnc_bitflagsCheck; // true
    [2 [+](_) 4 [+](_) 8, 1] <call> BIS_fnc_bitflagsCheck; // false
    [2 [+](_) 4 [+](_) 8, 1 [+](_) 32] <call> BIS_fnc_bitflagsCheck; // false

### Additional Information

See also:
:   [BIS_fnc_bitflagsFlip](BIS_fnc_bitflagsFlip "BIS fnc bitflagsFlip") [BIS_fnc_bitflagsSet](BIS_fnc_bitflagsSet "BIS fnc bitflagsSet") [BIS_fnc_bitflagsToArray](BIS_fnc_bitflagsToArray "BIS fnc bitflagsToArray") [BIS_fnc_bitflagsUnset](BIS_fnc_bitflagsUnset "BIS fnc bitflagsUnset")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_bitflagsCheck&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_bitflagsCheck&oldid=329417>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Bitwise](offline_stub "Category:Function Group: Bitwise")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")