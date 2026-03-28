From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Returns the array element with [minimum](min "min") numerical value. Engine solution to [BIS_fnc_lowestNum](BIS_fnc_lowestNum "BIS fnc lowestNum") and [BIS_fnc_findExtreme](BIS_fnc_findExtreme "BIS fnc findExtreme"). Therefore it is expected that supplied array consists of [Numbers](Number "Number") only. [Booleans](Boolean "Boolean") however are also supported and will be evaluated as [Numbers](Number "Number"): [true](true "true") - 1, [false](false "false") - 0. [nil](nil "nil") value treated as 0.

    ⚠

    Other non [Number](Number "Number") elements (not recommended) will be evaluated as 0 and **Bad conversion: scalar** message will be logged into .[rpt](rpt "rpt").

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   selectMin array

Parameters:
:   array: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Number](Number "Number") - element with [minimum](min "min") numerical value

### Examples

Example 1:
:   _min [=](a___b) selectMin [1,2,3,4,5]; //1

Example 2:
:   // Same as, for example:
    _min [=](a___b) _a <min> _b <min> _c <min> _d;
    // Only faster:
    _min [=](a___b) selectMin [_a,_b,_c,_d];

### Additional Information

See also:
:   [selectMax](selectMax "selectMax") [min](min "min") [max](max "max") [selectRandom](selectRandom "selectRandom") [select](select "select") [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectMin&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=selectMin&oldid=377100>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")