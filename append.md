From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.40") [1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")

Hover & click on the images for description

### Description

Description:
:   Appends array2 to the back of array1 modifying array1. See [insert](insert "insert") for an "appendUnique" equivalent.

    ⓘ

    append does not return array, it modifies the existing array. If you need to return a copy, use "[+](_ "+")":

    array3 [=](a___b) array1 [+](_) array2;

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array1 append array2

Parameters:
:   array1: [Array](Array "Array") of [Anything](Anything "Anything")
:   array2: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3];
    _arr append [4,5,6];
    <hint> <str> _arr; // [1,2,3,4,5,6]

### Additional Information

See also:
:   [set](set "set") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [insert](insert "insert") [+](_ "+") [apply](apply "apply") [select](select "select") [resize](resize "resize") [reverse](reverse "reverse") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=append&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Mar 09, 2015 - 00:41 (UTC)
:   _array1 append _array2;

    is roughly 1.2× faster (depending on array size) than

    _array1 [=](a___b) _array1 [+](_) _array2

    (Averaged over 10.000 iterations with two identical arrays containing the numbers 0 through 9)  
    The larger the arrays to append, the faster append is as it does not create a new array, which happens with array addition.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on May 21, 2015 - 10:27 (UTC)
:   Array "unshift" implementation using append, a faster alternative to [BIS_fnc_arrayUnShift](BIS_fnc_arrayUnShift "BIS fnc arrayUnShift"):

    KK_fnc_unshift [=](a___b) {
    <private> ["_arr", "_tmp"];
    _arr [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _tmp [=](a___b) [[_this](Magic_Variables#this) <select> 1];
    _tmp append _arr;
    _arr <resize> 0;
    _arr append _tmp;
    _arr
    };
    // Example
    arr [=](a___b) [1,2,3];
    [arr, 0] <call> KK_fnc_unshift; // both arr and return of function are [0,1,2,3]

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on May 21, 2015 - 15:21 (UTC)
:   Array "insert" implementation using append, much faster alternative to [BIS_fnc_arrayInsert](BIS_fnc_arrayInsert "BIS fnc arrayInsert"):

    KK_fnc_insert [=](a___b) {
    <private> ["_arr", "_i", "_res"];
    _arr [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _i [=](a___b) [_this](Magic_Variables#this) <select> 2;
    _res [=](a___b) [];
    _res append (_arr <select> [0, _i]);
    _res append ([_this](Magic_Variables#this) <select> 1);
    _res append (_arr <select> [_i, <count> _arr <-> _i]);
    _res;
    };
    // Example
    arr [=](a___b) [1,2,3,4];
    [arr, ["a","b"], 2] <call> KK_fnc_insert; // [1,2,"a","b",3,4]

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on May 21, 2015 - 15:52 (UTC)
:   A faster alternative to [BIS_fnc_arrayPushStack](BIS_fnc_arrayPushStack "BIS fnc arrayPushStack") using append:

    KK_fnc_pushStack [=](a___b) {
    [_this](Magic_Variables#this) <select> 0 append ([_this](Magic_Variables#this) <select> 1);
    [_this](Magic_Variables#this) <select> 0
    };
    // Example
    arr [=](a___b) [1,2,3];
    [arr, [4,5,6]] <call> KK_fnc_pushStack; // both arr and function return are [1,2,3,4,5,6]

Retrieved from "<https://community.bistudio.com/wiki?title=append&oldid=377193>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")