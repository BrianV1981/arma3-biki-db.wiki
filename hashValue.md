From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Processes provided *value*'s hash, and encodes it using [Base64](https://en.wikipedia.org/wiki/Base64). The hash algorithm is [FNV-1A 64bit](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function).

    ⓘ

    A hash value remains the same between game restarts but for [Object](Object "Object") and [Group](Group "Group") type, their hash being based on their [netId](netId "netId").

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   hashValue value

Parameters:
:   value: [Array](Array "Array"), [Boolean](Boolean "Boolean"), [Code](Code "Code"), [Config](Config "Config"), [Group](Group "Group"), [Namespace](Namespace "Namespace"), [NaN](NaN "NaN"), [Number](Number "Number"), [Object](Object "Object"), [Side](Side "Side") or [String](String "String")

Return Value:
:   [String](String "String") - base64-encoded 64 bits hash

### Examples

Example 1:
:   <private> _valueHash [=](a___b) hashValue "Hello There";

Example 2:
:   <private> _isCorrectPW [=](a___b) hashValue _enteredPassword [==](a____b) "eWkXUUqiinE";

Example 3:
:   hashValue (<systemTime> <joinString> ""); // Returns a unique hash value such as "xoMQ9qd7S60"

### Additional Information

See also:
:   [createHashMap](createHashMap "createHashMap") [values](values "values")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hashValue&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=hashValue&oldid=373375>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")