From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.44") [1.44](offline_stub "Category:Introduced with Arma 3 version 1.44")

Hover & click on the images for description

### Description

Description:
:   Attempts to sort given array either in ascending ([true](true "true")) or descending ([false](false "false")) order.

    ⚠

    This will **modify** the original array!

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array sort order

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything") - array to be sorted, can also be a nested array.  
      
    All array elements should be one of the following types:

    * [String](String "String") - Array of strings ["a","b","c"...]
    * [Number](Number "Number") - Array of numbers [1,2,3...]
    * [Array](Array "Array") - Array of subarrays [["a",1,2],["b",3,4],["c",5,6]...]. Subarrays should be of the same structure. Subarray elements other than [String](String "String") or [Number](Number "Number") will be ignored during sorting.

    Mixed arrays ["a",1,[true], ...] are not supported and results are undefined.
:   order: [Boolean](Boolean "Boolean") - sorting order.

    * [true](true "true"): ascending
    * [false](false "false"): descending

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _arr [=](a___b) [5.21725,1.30859,4,5.03028,1];
    _arr sort <true>;
    <hint> <str> _arr; //[1,1.30859,4,5.03028,5.21725]

Example 2:
:   _dev [=](a___b) ["ja","pa","pa","tram","tara"];
    _dev sort <false>;
    <hint> <str> _dev; //["tram","tara","pa","pa","ja"]

Example 3:
:   #define ASC <true>
    #define DESC <false>
    _scores [=](a___b) [[123,"bob",15],[123,"bill",20],[200,"dave",21],[200,"steve",11]];
    _scores sort DESC;
    <hint> <str> _scores; //[[200,"steve",11],[200,"dave",21],[123,"bob",15],[123,"bill",20]]

Example 4:
:   Sort buildings by distance and return position of the most distant building:

    _buildings [=](a___b) <player> <nearObjects> ["Land_Cargo_Patrol_V1_F", 500];
    _buildings [=](a___b) _buildings <apply> { [[_x](Magic_Variables#x) <distance> <player>, [_x](Magic_Variables#x)] };
    _buildings sort <false>;
    <hint> <format> [
    "Most distant building is at %1, distance %2 m",
    <getPos> (_buildings <select> 0 <select> 1),
    <round> (_buildings <select> 0 <select> 0)
    ];

### Additional Information

See also:
:   [lbSortBy](lbSortBy "lbSortBy") [lnbSortBy](lnbSortBy "lnbSortBy") [BIS_fnc_sortAlphabetically](BIS_fnc_sortAlphabetically "BIS fnc sortAlphabetically") [BIS_fnc_sortBy](BIS_fnc_sortBy "BIS fnc sortBy") [BIS_fnc_sortNum](BIS_fnc_sortNum "BIS fnc sortNum")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=sort&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 16, 2015 - 18:14 (UTC)
:   The algorithm for sorting subarrays: compare 1st element, if equal compare 2nd, if equal compare 3rd...etc.

Retrieved from "<https://community.bistudio.com/wiki?title=sort&oldid=377104>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.44](offline_stub "Category:Introduced with Arma 3 version 1.44")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")