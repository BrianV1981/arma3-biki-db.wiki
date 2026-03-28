From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Merges two [HashMaps](HashMap "HashMap").

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   hashMap1 merge hashMap2

Parameters:
:   hashMap1: [HashMap](HashMap "HashMap") - this HashMap will be modified
:   hashMap2: [HashMap](HashMap "HashMap") - all key-value pairs from this HashMap are added to *hashMap1*. If a key from *hashMap2* already exists in *hashMap1*, it doesn't overwrite the value in *hashMap1*.

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   hashMap1 merge [hashMap2, overwriteExisting]

Parameters:
:   hashMap1: [HashMap](HashMap "HashMap") - this HashMap will be modified
:   hashMap2: [HashMap](HashMap "HashMap") - all key-value pairs from this HashMap are added to *hashMap1*
:   overwriteExisting: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), keys from *hashMap1* that also exist in *hashMap2* are overwritten. When set to [true](true "true"), merging is faster

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _hashMap merge _otherHashMap;

Example 2:
:   <private> _hashmap1 [=](a___b) ["cow", "cat", "chicken"] <createHashMapFromArray> [100, 200, 200];
    <private> _hashmap2 [=](a___b) ["cow", "cat", "chicken", "camel"] <createHashMapFromArray> [150, 300, 400, 800];
    _hashmap1 merge _hashmap2; // _hashmap is [["cow",100],["cat",200],["chicken",200],["camel",800]]

Example 3:
:   <private> _hashmap1 [=](a___b) ["cow", "cat", "chicken"] <createHashMapFromArray> [100, 200, 200];
    <private> _hashmap2 [=](a___b) ["cow", "cat", "chicken", "camel"] <createHashMapFromArray> [150, 300, 400, 800];
    _hashmap1 merge [_hashmap2, <true>]; // _hashmap is [["cow",150],["cat",300],["chicken",400],["camel",800]]

Example 4:
:   <private> _hashmap1 [=](a___b) ["cow", "cat", "chicken"] <createHashMapFromArray> [100, 200, 200];
    <private> _hashmap2 [=](a___b) ["cow", "cat", "chicken", "camel"] <createHashMapFromArray> [150, 300, 400, 800];
    _hashmap1 merge [_hashmap2, <false>]; // _hashmap is [["cow",100],["cat",200],["chicken",200],["camel",800]] as Syntax 1

### Additional Information

See also:
:   [insert](insert "insert") [set](set "set")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=merge&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=merge&oldid=347592>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")