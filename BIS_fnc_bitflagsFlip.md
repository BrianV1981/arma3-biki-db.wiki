From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Flips one or more flags (set gets unset and vice versa) in the given flagset, represented with decimal or hexadecimal number  
    (Hexadecimal number representation is simply auto-converted into decimal by the engine)  
    To check which flags are present in given flagset use [BIS_fnc_bitflagsToArray](BIS_fnc_bitflagsToArray "BIS fnc bitflagsToArray")  
      
    **Limitations**:  
    Due to various limitations of the Real Virtuality engine this function is
    intended to work with unsigned 24 bit integers only. This means that the
    supported range is 2^0...2^24 (1...16777216)

Execution:
:   [call](call "call")

Groups:
:   [Bitwise](offline_stub "Category:Function Group: Bitwise")

### Syntax

Syntax:
:   [flagset, flag] call BIS_fnc_bitflagsFlip

Parameters:
:   flagset: [Number](Number "Number") - flagset
:   flag: [Number](Number "Number") - one or more flags to flip

Return Value:
:   [Number](Number "Number") - new flagset with given flag or flags flipped

### Examples

Example 1:
:   [1 [+](_) 16, 8] <call> BIS_fnc_bitflagsFlip; // 25 (which is 1 + 8 + 16)
    [25, 8] <call> BIS_fnc_bitflagsFlip; // 17 (which is 1 + 16)
    [2 [+](_) 4 [+](_) 8, 2 [+](_) 8] <call> BIS_fnc_bitflagsFlip; // 4
    [4, 2 [+](_) 8] <call> BIS_fnc_bitflagsFlip; // 14 (which is 2 + 4 + 8)

### Additional Information

See also:
:   [BIS_fnc_bitflagsSet](BIS_fnc_bitflagsSet "BIS fnc bitflagsSet") [BIS_fnc_bitflagsCheck](BIS_fnc_bitflagsCheck "BIS fnc bitflagsCheck") [BIS_fnc_bitflagsToArray](BIS_fnc_bitflagsToArray "BIS fnc bitflagsToArray") [BIS_fnc_bitflagsUnset](BIS_fnc_bitflagsUnset "BIS fnc bitflagsUnset")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_bitflagsFlip&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_bitflagsFlip&oldid=328595>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Bitwise](offline_stub "Category:Function Group: Bitwise")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")