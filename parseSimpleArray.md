From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

Hover & click on the images for description

### Description

Description:
:   Converts given, formatted as simple array, [String](String "String") into a valid [Array](Array "Array"). Simple array is array consisting of [Numbers](Number "Number"), [Strings](String "String"), [Booleans](Boolean "Boolean") and [Arrays](Array "Array") of all of the above.
    This command is almost **4× faster** than similar uncached [call](call "call") [compile](compile "compile") method. And because [call](call "call") [compile](compile "compile") is not required, it is also **more secure** and primarily intended for use with [callExtension](callExtension "callExtension") to parse the [String](String "String") output into [Array](Array "Array").

    ⓘ

    Since Arma 3 v1.96 the command tolerates extra spaces and supports single quotes. The only recognised keywords (case **in**sensitive) are:

    * true - translates into [true](true "true")
    * false - translates into [false](false "false")
    * nil - translates into [nil](nil "nil")
    * null - translates into [nil](nil "nil")
    * <null> - translates into [nil](nil "nil") (*not* [objNull](objNull "objNull"))
    * any - translates into [nil](nil "nil")

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   parseSimpleArray stringArray

Parameters:
:   stringArray: [String](String "String") - string formatted as simple array

Return Value:
:   [Array](Array "Array") - valid array

### Examples

Example 1:
:   <private> _arr [=](a___b) parseSimpleArray "[1,2,3]";

Example 2:
:   <private> _array1 [=](a___b) [1, "2", <true>, [4, "five", <false>]];
    <private> _array2 [=](a___b) parseSimpleArray "[1,""2"",true,[4,""five"",false]]";
    _array1 <isEqualTo> _array2; // true

Example 3:
:   _bool [=](a___b) <true>;
    _num [=](a___b) 123.45;
    _str [=](a___b) "ok";
    _arr [=](a___b) [1, <false>, "cool"];
    _res [=](a___b) parseSimpleArray <format> ["[%1,%2,%3,%4]", _bool, _num, <str> _str, <str> _arr];
    // note how _bool and _num do not need str, however if used anyway, the result in this case would be identical
    <hint> <str> _res; // returns [true,123.45,"ok",[1,false,"cool"]]

### Additional Information

See also:
:   [set](set "set") [resize](resize "resize") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [select](select "select") [apply](apply "apply") [reverse](reverse "reverse") [count](count "count") [find](find "find") [in](in "in") [forEach](forEach "forEach") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [arrayIntersect](arrayIntersect "arrayIntersect") [callExtension](callExtension "callExtension")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=parseSimpleArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=parseSimpleArray&oldid=363379>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")