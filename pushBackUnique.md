From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Adds element to the back of the given array but only if it is unique to the array. The index of the added element is returned upon success, otherwise -1. This command modifies the original array.

    ⓘ

    Adding string elements is **case sensitive**.

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array pushBackUnique element

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   element: [Anything](Anything "Anything")

Return Value:
:   [Number](Number "Number") - index of inserted element or -1

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3];
    _index [=](a___b) _arr pushBackUnique 3;
    <hint> <str> [_index, _arr]; // [-1,[1,2,3]]

Example 2:
:   _arr [=](a___b) [1,2,3];
    _index [=](a___b) _arr pushBackUnique 4;
    <hint> <str> [_index, _arr]; // [3,[1,2,3,4]]

### Additional Information

See also:
:   [pushBack](pushBack "pushBack") [select](select "select") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [count](count "count") [find](find "find") [in](in "in") [forEach](forEach "forEach") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [arrayIntersect](arrayIntersect "arrayIntersect") [apply](apply "apply") [BIS_fnc_arrayPushStack](BIS_fnc_arrayPushStack "BIS fnc arrayPushStack") [BIS_fnc_arrayPush](BIS_fnc_arrayPush "BIS fnc arrayPush")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=pushBackUnique&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=pushBackUnique&oldid=377140>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")