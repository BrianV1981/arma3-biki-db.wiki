From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Changes the element at the given zero-based index of the [array](Array "Array").

    ⓘ

    If the index is out of bounds, the array will [resize](resize "resize") to incorporate the index as its last value, padding with [nil](nil "nil") as necessary (see [Example 4](#Example_4)).

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   array set [index, value]

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   index: [Number](Number "Number") - 0-based array index. [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") negative index can be used to select from the end of the array, i.e. -1 means last array element.
:   value: [Anything](Anything "Anything")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Alternative Syntax

Syntax:
:   hashMap set [key, value, insertOnly]

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   key: [HashMapKey](HashMapKey "HashMapKey")
:   value: [Anything](Anything "Anything")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   insertOnly: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if set to [true](true "true"), set the value only if the key does not exist already

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if the key is new to the hashmap, [true](true "true") if a value got overwritten

### Examples

Example 1:
:   _arrayOne set [0, "Hello"];

Example 2:
:   Append "Bye" as last element to _arrayTwo:

    _arrayTwo set [<count> _arrayTwo, "Bye"];

Example 3:
:   Replace the last element of _arrayThree with 23:

    _arrayThree set [(<count> _arrayThree) <-> 1, 23];

Example 4:
:   Using set with an index that is out of bounds:

    <private> _array [=](a___b) ["A"];
    _array set [2, "C"]; // _array is now ["A", nil, "C"]
    _array set [1, "B"]; // _array is now ["A", "B", "C"]

Example 5:
:   <private> _myHashMap [=](a___b) <createHashMap>;
    _myHashMap set ["key", "value1", <true>]; // "key" value is set to "value1"
    _myHashMap set ["key", "value2", <true>]; // "key" value is still "value1" as "key" already exists in the hashmap

### Additional Information

See also:
:   [resize](resize "resize") [reverse](reverse "reverse") [select](select "select") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=set&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=set&oldid=377132>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")