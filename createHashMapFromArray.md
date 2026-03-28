From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Creates a new [HashMap](HashMap "HashMap") and initializes it from a key-value pair array

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   createHashMapFromArray [[key1, value1], [key2, value2], ...]

Parameters:
:   keyN: [HashMapKey](HashMapKey "HashMapKey")
:   valueN: [Anything](Anything "Anything")

Return Value:
:   [HashMap](HashMap "HashMap")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Alternative Syntax

Syntax:
:   keys createHashMapFromArray values

Parameters:
:   keys: [Array](Array "Array") of [HashMapKeys](HashMapKey "HashMapKey")
:   values: [Array](Array "Array") of [Anything](Anything "Anything")

    ⓘ

    Size of *keys* and size of *values* arrays do not need to be equal. Missing values will be filled with [nil](nil "nil").

Return Value:
:   [HashMap](HashMap "HashMap")

### Examples

Example 1:
:   createHashMapFromArray [["a", 1], ["b", 2], ["c", 3]];

Example 2:
:   [1, 2, 3, 4] createHashMapFromArray []; // returns [[1, <null>], [2, <null>], [4, <null>], [3, <null>]]

Example 3:
:   [1, 2, 3] createHashMapFromArray ["one", "two", "three", "four"]; // returns [[1, "one"], [2, "two"], [3, "three"]]

### Additional Information

See also:
:   [createHashMap](createHashMap "createHashMap")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createHashMapFromArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=createHashMapFromArray&oldid=377214>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")