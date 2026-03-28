From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Retrieves a value out of a [HashMap](HashMap "HashMap") after looking it up by its key. When the HashMap doesn't contain the key, the default value is returned

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   hashMap getOrDefault [key, defaultValue, setDefault]

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   key: [HashMapKey](HashMapKey "HashMapKey") - case sensitive key
:   defaultValue: [Anything](Anything "Anything") - (Optional, default [nil](nil "nil"))

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
:   setDefault: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if set to [true](true "true") and value does not exist in provided hash map, *defaultValue* will be added to the hash map

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   <private> _myValue [=](a___b) _myHashMap getOrDefault ["a", "Not Found!"];

Example 2:
:   <private> _myValue [=](a___b) _hashMap getOrDefault ["a", "Not Found!", <true>]; // will add default value to the hash map if it does not exist

Example 3:
:   <private> _array [=](a___b) _hashmap getOrDefault [_key, [], <true>]; // a new array will be created if it doesn't exist
    _array <pushBack> _item; // _item will be added to the array (the one in the hashmap is updated by reference)

### Additional Information

See also:
:   [getOrDefaultCall](getOrDefaultCall "getOrDefaultCall") [HashMap](HashMap "HashMap") [get](get "get")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getOrDefault&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getOrDefault&oldid=348340>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")