From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Intersects two arrays returning an array of unique common elements, avoiding [nil](nil "nil") values.
    Using the same array as both parameters will return unique elements of that array.
    Intersects only the first dimension of said arrays.

    ⓘ

    From Arma 3 v 2.14 the order of the intersected elements would follow 'array1' order

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   array1 arrayIntersect array2

Parameters:
:   array1: [Array](Array "Array") of [Anything](Anything "Anything")
:   array2: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything")

### Examples

Example 1:
:   _arr1 [=](a___b) [1,2,3,4,5,2,3,4];
    _arr2 [=](a___b) [4,5,6,1,2,3,5,6];
    <hint> <str> (_arr1 arrayIntersect _arr2); // [4,5,1,2,3]

Example 2:
:   _arr [=](a___b) [1,2,3,1,2,3,1,2,3,4,5];
    <hint> <str> (_arr arrayIntersect _arr); // [1,2,3,4,5]

Example 3:
:   Remove [nils](nil "nil"):

    <hint> <str> ([1,2,<nil>,3] arrayIntersect [1,2,<nil>,3]); // [1,2,3]

Example 4:
:   Also works with array elements which are [equal](isEqualTo "isEqualTo"):

    <hint> <str> ([[1],[2],[3]] arrayIntersect [[2],[3],[4]]); // [[2],[3]]

Example 5:
:   This command is case-sensitive:

    ["cAse"] arrayIntersect ["cAse"]; // ["cAse"]
    ["cAse"] arrayIntersect ["casE"]; // []

### Additional Information

See also:
:   [append](append "append") [set](set "set") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [apply](apply "apply") [select](select "select") [resize](resize "resize") [reverse](reverse "reverse") [count](count "count") [find](find "find") [in](in "in") [forEach](forEach "forEach") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [sort](sort "sort") [param](param "param") [params](params "params") [toArray](toArray "toArray") [toString](toString "toString") [splitString](splitString "splitString") [joinString](joinString "joinString") [BIS_fnc_arrayPushStack](BIS_fnc_arrayPushStack "BIS fnc arrayPushStack") [BIS_fnc_arrayPush](BIS_fnc_arrayPush "BIS fnc arrayPush")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=arrayIntersect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on May 26, 2024 - 16:50 (UTC)
:   Selectively filter out elements from _arrayA based on _arrayB.

    * Designed to remove the first occurrence of each element found in _arrayB from _arrayA.
    * Useful in removing elements where duplicates may exist.

    <private> _arrayA [=](a___b) [1, 2, 3, 2, 4, 5, 4];
    <private> _arrayB [=](a___b) [2, 2, 4];
    {
    <private> _index [=](a___b) _arrayA <find> [_x](Magic_Variables#x);
    <if> (_index [!=](a____b) -1) <then>
    {
    _arrayA <deleteAt> _index;
    };
    } <forEach> _arrayB;
    _arrayA; // is now [1, 3, 5, 4]

Retrieved from "<https://community.bistudio.com/wiki?title=arrayIntersect&oldid=377192>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")