From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Applies the given code to each element of the given data structure and collects the results in an array.

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   array apply code

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   code: [Code](Code "Code") - code to be executed on each element of the array. The current element value is stored in the magic variable [_x](Magic_Variables#x "Magic Variables").

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything") - resulting array

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Alternative Syntax

Syntax:
:   hashmap apply code

Parameters:
:   hashmap: [HashMap](HashMap "HashMap")
:   code: [Code](Code "Code") - code to be executed on each key-value pair of the hashmap. The current key is stored in the magic variable [_x](Magic_Variables#x "Magic Variables"), the corresponding value is stored in [_y](Magic_Variables#y "Magic Variables").

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything") - resulting array

### Examples

Example 1:
:   <private> _arr [=](a___b) [1,2,3,4,5,6,7,8,9,0] apply { [1,0] <select> ([_x](Magic_Variables#x) [%](a___b) 2 [==](a____b) 0) }; // [1,0,1,0,1,0,1,0,1,0]

Example 2:
:   <private> _arr [=](a___b) [1,2,3,4,5,6,7,8,9,0] apply { [_x](Magic_Variables#x) [^](a___b) [_x](Magic_Variables#x) }; // [1,4,27,256,3125,46656,823543,16777216,387420480,1]

Example 3:
:   <private> _arr1 [=](a___b) [];
    _arr1 <resize> 20;
    _arr2 [=](a___b) _arr1 apply { 0 }; // [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]

Example 4:
:   [0,1,2,3,4] apply { <str> [_x](Magic_Variables#x) }; // ["0","1","2","3","4"]

Example 5:
:   <private> _hashmap [=](a___b) <createHashMapFromArray> [["Key 1", "Value 1"], ["Key 2", "Value 2"]];
    <private> _array [=](a___b) _hashmap apply { [_y](Magic_Variables#y) [+](_) " Test" }; // ["Value 2 Test","Value 1 Test"]

### Additional Information

See also:
:   [set](set "set") [resize](resize "resize") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [select](select "select") [reverse](reverse "reverse") [count](count "count") [find](find "find") [in](in "in") [forEach](forEach "forEach") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [arrayIntersect](arrayIntersect "arrayIntersect")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=apply&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Fusselwurm](offline_stub "User:Fusselwurm") - [c](offline_stub "Special:Contributions/Fusselwurm")
:   Posted on Feb 18, 2016 - 11:03 (UTC)
:   (to anyone else wondering, I took a minute to get it) this is [Array.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) in JavaScript

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Feb 11, 2018 - 23:02 (UTC)
:   if performance really is an issue, apply seems to be (very) slightly faster than [forEach](forEach "forEach") (by more or less one percent, 0.7-1.5% in my tests to be precise).

Retrieved from "<https://community.bistudio.com/wiki?title=apply&oldid=377840>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")