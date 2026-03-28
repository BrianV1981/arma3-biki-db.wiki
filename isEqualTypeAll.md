From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

Hover & click on the images for description

### Description

Description:
:   Compares types of all elements of an array to the type of a single value. Since Arma 3 v2.09.149634 no additional check is needed to make sure the first argument is an [Array](Array "Array").

    ⚠

    An empty array will return [false](false "false") (see [Example 2](#Example_2)).

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   arr isEqualTypeAll val

Parameters:
:   arr: [Anything](Anything "Anything") - (was [Array](Array "Array") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10"))
:   val: [Anything](Anything "Anything")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3,4,5,6,7,8,9,0];
    _arr isEqualTypeAll ""; // false
    _arr isEqualTypeAll 0; // true

Example 2:
:   [] isEqualTypeAll ""; // false
    [""] isEqualTypeAll ""; // true

Example 3:
:   0 isEqualTypeAll ""; // false
    0 isEqualTypeAll 0; // false
    [0] isEqualTypeAll 0; // true

### Additional Information

See also:
:   [isEqualTypeArray](isEqualTypeArray "isEqualTypeArray") [isEqualTypeAny](isEqualTypeAny "isEqualTypeAny") [isEqualType](isEqualType "isEqualType") [isEqualTypeParams](isEqualTypeParams "isEqualTypeParams") [param](param "param") [params](params "params") [isEqualTo](isEqualTo "isEqualTo") [typeName](typeName "typeName")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isEqualTypeAll&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isEqualTypeAll&oldid=377824>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")