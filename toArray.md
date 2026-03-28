From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts the supplied [String](String "String") into an [Array](Array "Array") of [Numbers](Number "Number"). The numbers in the created array are the decimal [Unicode](https://en.wikipedia.org/wiki/Unicode) representations of characters.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since v2.04 this command can also handle [HashMaps](HashMap "HashMap"). See alternative syntax.

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax 1

Syntax:
:   toArray string

Parameters:
:   string: [String](String "String")

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Syntax 2

Syntax:
:   toArray hashMap

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")

Return Value:
:   [Array](Array "Array") - array in format [[key, key, ...], [value, value, ...]]

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Syntax 3

Syntax:
:   hashMap toArray splitArrays

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   splitArrays: [Boolean](Boolean "Boolean") - see return value

Return Value:
:   [Array](Array "Array") - array in either one of the following formats:

    * splitArrays: [true](true "true") - [[key1, key2, ...], [value1, value2, ...]]
    * splitArrays: [false](false "false") - [[key1, value1], [key2, value2], ...] This is **very inefficient** since the engine has to create many small arrays

### Examples

Example 1:
:   <hint> <format> ["%1", toArray "AaŒ"];// Returns "[65,97,338]"

Example 2:
:   toArray _hashMap <params> ["_keys", "_values"];

Example 3:
:   <private> _hashmap [=](a___b) ["cow", "cat", "chicken"] <createHashMapFromArray> [10000, 20000, 20000];
    _hashmap toArray <true>; // returns [["cow", "cat", "chicken"], [10000, 20000, 20000]] - same as Syntax 2
    _hashmap toArray <false>; // returns [["cow", 10000], ["cat", 20000], ["chicken", 20000]]

### Additional Information

See also:
:   [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [select](select "select") [in](in "in") [find](find "find") [toString](toString "toString") [count](count "count") [deleteAt](deleteAt "deleteAt") [splitString](splitString "splitString") [joinString](joinString "joinString") [toUpperANSI](toUpperANSI "toUpperANSI")[Unicode Character Table](http://www.utf8-chartable.de/)

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=toArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=toArray&oldid=377121>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")