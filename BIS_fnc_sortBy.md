From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.58") [0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")

Hover & click on the images for description

### Description

Description:
:   Sorts an array according to given algorithm. See [sort](sort "sort") for simple sorts.

Execution:
:   [call](call "call")

Groups:
:   [Arrays](offline_stub "Category:Function Group: Arrays")

### Syntax

Syntax:
:   [array, parameters, algorithm, direction, filter] call BIS_fnc_sortBy

Parameters:
:   array: [Array](Array "Array") - any unsorted array. Can contain any types
:   parameters: [Array](Array "Array")

    * used in the eval algorithm
    * input params are referenced in the sorting algorithm by _input0..9
    * a maximum of 10 input params is supported (0-9)
:   algorithm: [Code](Code "Code") - (Optional, default { [_x](Magic_Variables#x) })

    * needs to return [String](String "String"), [Number](Number "Number") or [Array](Array "Array") - see [sort](sort "sort")
    * [_x](Magic_Variables#x "Magic Variables") refers to array item
:   direction: [String](String "String") - (Optional, default "ASCEND") case-insensitive

    * "ASCEND" for ascending sorting
    * "DESCEND" (or anything else) for descending sorting
:   filter: [Code](Code "Code") - (Optional, default { <true> }) code that needs to evaluate true for the array item to be sorted, otherwise item is removed

Return Value:
:   [Array](Array "Array") - sorted array

### Examples

Example 1:
:   // sort numbers from lowest to highest
    _sortedNumbers [=](a___b) [[1,-80,0,480,15,-40], [], {[_x](Magic_Variables#x)}, "ASCEND"] <call> BIS_fnc_sortBy;

Example 2:
:   // sort helicopters by distance from player
    _closestHelicopters [=](a___b) [[_heli1,_heli2,_heli3], [], { <player> <distance> [_x](Magic_Variables#x) }, "ASCEND"] <call> BIS_fnc_sortBy;

Example 3:
:   // sort enemy by distance from friendly unit (referenced by local variable), the furthest first
    _furtherstEnemy [=](a___b) [[_enemy1,_enemy2,_enemy3], [_friendly], { _input0 <distance> [_x](Magic_Variables#x) }, "DESCEND", { <canMove> [_x](Magic_Variables#x) }] <call> BIS_fnc_sortBy;

### Additional Information

See also:
:   [BIS_fnc_sortAlphabetically](BIS_fnc_sortAlphabetically "BIS fnc sortAlphabetically") [BIS_fnc_sortNum](BIS_fnc_sortNum "BIS fnc sortNum") [sort](sort "sort")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_sortBy&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_sortBy&oldid=327964>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Arrays](offline_stub "Category:Function Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")