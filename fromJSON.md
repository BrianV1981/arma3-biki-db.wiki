From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Obtain the game value from the provided [JSON](https://en.wikipedia.org/wiki/JSON)-formatted string.

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   fromJSON jsonValue

Parameters:
:   jsonValue: [String](String "String") - JSON data

Return Value:
:   Can be one of:

    * [HashMap](HashMap "HashMap")
    * [Array](Array "Array")
    * [Number](Number "Number")
    * [String](String "String")
    * [Boolean](Boolean "Boolean")
    * [nil](nil "nil")

### Examples

Example 1:
:   <private> _myNumber [=](a___b) fromJSON "42"; // _myNumber is 42
    <private> _myString [=](a___b) fromJSON """Hello there"""; // _myString is "Hello there"
    <private> _myArray [=](a___b) fromJSON "[42, ""Hello there"", true]"; // _myArray is [42, "Hello there", true]
    <private> _myHash [=](a___b) fromJSON "{""key1"": ""value1"", ""key2"": ""value2""}" // _myHash is [["key2", "value2"], ["key1", "value1"]]
    // Important: [] indicates array, {} and : indicates hash

### Additional Information

See also:
:   [toJSON](toJSON "toJSON") [parseSimpleArray](parseSimpleArray "parseSimpleArray")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fromJSON&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=fromJSON&oldid=373363>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")