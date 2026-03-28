From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

Hover & click on the images for description

### Description

Description:
:   Removes array element at the given index and returns removed element (modifies the original array, just like [resize](resize "resize") or [set](set "set")).

    ⓘ

    For the main [Array](Array "Array") variant, if the index is a negative [Number](Number "Number"), no error will appear, making it ideal for using with [find](find "find") (see [Example 2](#Example_2)) or [findIf](findIf "findIf") (see [Example 3](#Example_3)).

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax 1

Syntax:
:   array deleteAt index

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   index: [Number](Number "Number") - see the note in description

Return Value:
:   [Anything](Anything "Anything") - returns the deleted element or [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Syntax 2

Syntax:
:   hashMap deleteAt key

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   key: [HashMapKey](HashMapKey "HashMapKey")

Return Value:
:   [Anything](Anything "Anything")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   array deleteAt indexes

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   indexes: [Array](Array "Array") - multiple indexes, negative indexes are supported and would remove elements counting from the end of array (see [Example 4](#Example_4)).

Return Value:
:   [Array](Array "Array") - deleted elements in order of user supplied indexes

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3];
    _rem [=](a___b) _arr deleteAt 1;
    <hint> <str> [_rem, _arr]; // [2, [1, 3]]

Example 2:
:   _arr [=](a___b) [1,2,3];
    _arr deleteAt (_arr <find> 0); // non existent item
    <hint> <str> _arr; // [1,2,3]
    _arr deleteAt (_arr <find> 2); // existent item
    <hint> <str> _arr; // [1,3]

Example 3:
:   _arr [=](a___b) [1,2,3];
    _arr deleteAt (_arr <findIf> {([_x](Magic_Variables#x) [%](a___b) 5) [==](a____b) 0}); // Remove first number that's divisible by 5
    <hint> <str> _arr; // [1,2,3]
    _arr deleteAt (_arr <findIf> {([_x](Magic_Variables#x) [%](a___b) 2) [==](a____b) 0}); // Remove first number that's divisible by 2
    <hint> <str> _arr; // [1,3]

Example 4:
:   _arr [=](a___b) [1,2,3,4];
    _res [=](a___b) _arr deleteAt [-1, 0]; // Remove the last and the first array element
    systemchat <str> [_res, _arr]; // [[4,1],[2,3]]

### Additional Information

See also:
:   [deleteRange](deleteRange "deleteRange") [set](set "set") [resize](resize "resize") [select](select "select") [in](in "in") [find](find "find") [findIf](findIf "findIf") [toArray](toArray "toArray") [toString](toString "toString") [forEach](forEach "forEach") [count](count "count") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [apply](apply "apply") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [arrayIntersect](arrayIntersect "arrayIntersect") [splitString](splitString "splitString") [joinString](joinString "joinString")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=deleteAt&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Oct 15, 2014 - 16:55 (UTC)
:   _array deleteAt 0;

    is almost 60x faster than

    _array [=](a___b) _array <-> [_array <select> 0]

    (Tested with an array of 10.000 strings, iterating through it using a for-from-to-do loop)

[Highhead](offline_stub "User:Highhead (page does not exist)") - [c](offline_stub "Special:Contributions/Highhead")
:   Posted on Mar 04, 2016 - 15:58 (UTC)
:   Deleting from an array with foreach and _foreachIndex variable is tricky.
    The array is being altered, the _foreachIndex won't keep up and other elements in the array will be skipped and in worst case not being deleted.
    If you delete elements from an array in descending order (using while or for) it will work.

[Igneous01](offline_stub "User:Igneous01") - [c](offline_stub "Special:Contributions/Igneous01")
:   Posted on Feb 09, 2017 - 22:45 (UTC)
:   To expand on Highheads comment above - this is because forEach implements iterators to traverse a collection, which are read only by definition.
    The variable _x is an iterator that points to the current item in the collection. Trying to alter _x will have no effect.

    <private> _array [=](a___b) [1,2,3,4,5,6,7,8];
    { [_x](Magic_Variables#x) [=](a___b) 2; } <forEach> _array
    // _array is still [1,2,3,4,5,6,7,8]

    When trying to use deleteAt inside forEach, the behaviour would be undefined as you are invalidating the iterator reference, and it will not know how to traverse to the next element.
    In short, only use forEach when reading data from an array.
    For more info about iterators, see C++ Iterators.

[Freghar](offline_stub "User:Freghar") - [c](offline_stub "Special:Contributions/Freghar")
:   Posted on Feb 01, 2021 - 18:06 (UTC)
:   As you would expect from a simple array implementation,

    array deleteAt (<count> array <-> 1);

    is virtually zero cost (0.0005ms on an array of 1000000 elements), while

    array deleteAt 0;

    is very performance heavy (0.7ms on the same huge array).

Retrieved from "<https://community.bistudio.com/wiki?title=deleteAt&oldid=377171>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")