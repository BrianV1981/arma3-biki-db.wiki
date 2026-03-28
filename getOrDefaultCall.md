From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

Hover & click on the images for description

### Description

Description:
:   Retrieves a value from the [HashMap](HashMap "HashMap") for the given 'key', executes given 'code' if key was not found and returns result. Additionally sets key to the code result value if 'set' is true.

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   hashMap getOrDefaultCall [key, code, set]

Parameters:
:   hashMap: [HashMap](HashMap "HashMap")
:   key: [HashMapKey](HashMapKey "HashMapKey") - case-sensitive key
:   code: [Code](Code "Code") - (Optional, default [nil](nil "nil")) - [Code](Code "Code") to execute if the key does not exist
:   set: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true") and value does not exist in the provided hash map, the result of the *code* execution will be added to the hash map

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   _hashmap getOrDefaultCall [123, { <systemChat> "The key 123 does not exist and will be created and assigned 345"; 345 }, <true>];

### Additional Information

See also:
:   [getOrDefault](getOrDefault "getOrDefault") [HashMap](HashMap "HashMap") [get](get "get")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getOrDefaultCall&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getOrDefaultCall&oldid=339004>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")