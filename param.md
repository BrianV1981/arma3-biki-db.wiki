From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Extracts a single value with given index from input argument, similar to [BIS_fnc_param](BIS_fnc_param "BIS fnc param"). When used without argument, as shown in main syntax, internal variable [_this](Magic_Variables#this "Magic Variables"), which is usually available inside functions and event handlers, is used as argument. If input argument is not an array, it will be converted to 1 element array.
      
      
    If extracted item of input with given index is undefined, of the wrong type or of the wrong length (if the item is an array), default value is used instead. Since Arma 3 v1.54, onscreen errors are displayed for when the input is of the wrong type or size.

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   param [index, defaultValue, expectedDataTypes, expectedArrayCount]

Parameters:
:   index: [Number](Number "Number") - index of required item in the input array.
:   defaultValue: [Anything](Anything "Anything") - (Optional) a default value to return if input is undefined, of the wrong type or of the wrong length (if the item is an array).
:   expectedDataTypes: [Array](Array "Array") of direct  [Data Types](offline_stub "Category:Data Types") - (Optional) checks if passed value is one of listed  [Data Types](offline_stub "Category:Data Types"). If not, default value is used instead. Empty array [] means every data type is accepted.
:   expectedArrayCount: [Number](Number "Number") or [Array](Array "Array") - (Optional) a single size or array of sizes. If passed input value is an array, checks that it has a certain number of elements. If not, default value is used instead. Empty array [] means any size is accepted.

Return Value:
:   [Anything](Anything "Anything") - extracted value on success or default value otherwise. [Nothing](Nothing "Nothing") if syntax error occurred.

### Alternative Syntax

Syntax:
:   argument param [index, defaultValue, expectedDataTypes, expectedArrayCount]

Parameters:
:   argument: [Anything](Anything "Anything") - a usual array of params is expected. If a non-array value is passed, it will be converted to 1 element array
:   index: [Number](Number "Number") - index of required item in the input array.
:   defaultValue: [Anything](Anything "Anything") - (Optional) a default value to return if input is undefined, of the wrong type or of the wrong length (if the item is an array).
:   expectedDataTypes: [Array](Array "Array") of direct  [Data Types](offline_stub "Category:Data Types") - (Optional) checks if passed value is one of listed  [Data Types](offline_stub "Category:Data Types"). If not, default value is used instead. Empty array [] means every data type is accepted.
:   expectedArrayCount: [Number](Number "Number") or [Array](Array "Array") - (Optional) a single size or array of sizes. If passed input value is an array, checks that it has a certain number of elements. If not, default value is used instead. Empty array [] means any size is accepted.

Return Value:
:   [Anything](Anything "Anything") - extracted value on success or default value otherwise. [Nothing](Nothing "Nothing") if syntax error occurred.

### Examples

Example 1:
:   [1, 2, 3] <call>
    {
    <private> _one [=](a___b) param [0, 1];
    <private> _two [=](a___b) param [1, 2];
    <private> _three [=](a___b) param [2, 3];
    // ...
    };

Example 2:
:   [123] <call>
    {
    <private> _val [=](a___b) param [0];
    };
    // Below would produce the same result as above
    123 <call>
    {
    <private> _val [=](a___b) param [0];
    };

Example 3:
:   _z [=](a___b) <position> <player> param [2, 0];
    <if> (_z [>](a_greater_b) 10) <then>
    {
    <hint> "YOU ARE FLYING!";
    };

Example 4:
:   fnc [=](a___b)
    {
    <private> _pos [=](a___b) param [0, [0,0,0], [<objNull>, []], [2,3]];
    <private> _rad [=](a___b) param [1, 0, [0]];
    _pos <nearObjects> _rad;
    };
    [<position> <player>, 25] <call> fnc; // ok
    [<player>, 25] <call> fnc; // ok
    [25, <player>] <call> fnc; // default values are used

### Additional Information

See also:
:   [params](params "params") [select](select "select") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [in](in "in") [find](find "find") [findIf](findIf "findIf") [toArray](toArray "toArray") [toString](toString "toString") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [arrayIntersect](arrayIntersect "arrayIntersect") [splitString](splitString "splitString") [joinString](joinString "joinString") [isEqualTypeAll](isEqualTypeAll "isEqualTypeAll") [isEqualType](isEqualType "isEqualType") [isEqualTypeParams](isEqualTypeParams "isEqualTypeParams") [isEqualTypeArray](isEqualTypeArray "isEqualTypeArray") [isEqualTypeAny](isEqualTypeAny "isEqualTypeAny") [typeName](typeName "typeName") [BIS_fnc_param](BIS_fnc_param "BIS fnc param")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=param&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=param&oldid=369264>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")