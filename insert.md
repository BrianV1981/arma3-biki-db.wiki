From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Inserts multiple values into [Array](Array "Array")/[String](String "String")/[HashMap](HashMap "HashMap").  
    The [String](String "String") variant also supports [forceUnicode](forceUnicode "forceUnicode"). In the event of a [HashMap](HashMap "HashMap"), values, if they already exist, are replaced.

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")[Arrays](offline_stub "Category:Command Group: Arrays")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax 1

Syntax:
:   array insert [index, valuesToInsert, onlyIfUnique]

Parameters:
:   array : [Array](Array "Array") of [Anything](Anything "Anything")
:   index: [Number](Number "Number") - index at which the values will be inserted, -1 for append, [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") -2 for inserting at the second-to-last position, -3 before that, etc.
:   valuesToInsert: [Array](Array "Array") of [Anything](Anything "Anything") - values to insert at the specified index
:   onlyIfUnique: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) only insert if the value is unique in the array, like [pushBackUnique](pushBackUnique "pushBackUnique")

Return Value:
:   [Nothing](Nothing "Nothing")

### Syntax 2

Syntax:
:   string insert [index, substring]

Parameters:
:   string : [String](String "String")
:   index: [Number](Number "Number") - index at which the values will be inserted, -1 for append
:   substring: [String](String "String") - string to insert

Return Value:
:   [String](String "String") - the new string

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Syntax 3

Syntax:
:   hashMap insert [[key1, value1], [key2, value2], ...]

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   keyN: [HashMapKey](HashMapKey "HashMapKey")
:   valueN: [Anything](Anything "Anything")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Syntax 4

Syntax:
:   hashMap insert [splitArray, [keysAndValues]]

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   splitArray: [Boolean](Boolean "Boolean") - determines *keysAndValues* format (see *keysAndValues*'s description)
:   keysAndValues: [Array](Array "Array") - in format depending on *splitArray*'s value:

    * [true](true "true") - [[key1, key2, ...], [value1, value2, ...]]
    * [false](false "false") - [[key1, value1], [key2, value2], ...] (same as [Syntax 3](#Syntax_3), see [Example 3](#Example_3) for the correct format)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "Test" insert [0, "Radio"]; // returns "RadioTest"
    "Test" insert [2, "Radio"]; // returns "TeRadiost"
    "Test" insert [-1, "Radio"]; // returns "TestRadio"

Example 2:
:   <private> _array [=](a___b) ["a", "b", "c"];
    _array insert [0, ["w"]]; // _array is now ["w", "a", "b", "c"]
    <private> _array [=](a___b) ["a", "b", "c"];
    _array insert [-1, ["w"]]; // _array is now ["a", "b", "c", "w"]
    <private> _array [=](a___b) ["a", "b", "c"];
    _array insert [-2, ["w"]]; // _array is now ["a", "b", "w", "c"] // Arma 3 v2.14

Example 3:
:   // Notice how the size of the right array changes depending on the format of keysAndValues format
    <private> _map [=](a___b) <createHashMap>;
    _map insert [<false>, ["one", 1]];
    <private> _map [=](a___b) <createHashMap>;
    _map insert [<true>, ["one"], [1]];

### Additional Information

See also:
:   [HashMap](HashMap "HashMap") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [append](append "append") [+](_ "+") [merge](merge "merge")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=insert&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=insert&oldid=377154>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")