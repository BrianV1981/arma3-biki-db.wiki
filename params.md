From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Parses input argument into array of [private](private "private") variables. When used without argument, as shown in main syntax, internal variable [_this](Magic_Variables#this "Magic Variables"), which is usually available inside functions and event handlers, is used as argument.  
      
    In addition to simple parsing directly into variables, input can be tested in case it is undefined, of the wrong type or of the wrong size (if array) and substituted if necessary with default values. Since Arma 3 v1.54, onscreen errors are displayed for when the input is of the wrong type or size.

    ⚠

    All variables names must start with underscore and be enclosed in quotes: params ["_myVar1", "_myVar2"];

    ⓘ

    It is a good practice to make your local variables **private** (through [private](private "private") or params) in order to avoid overwriting a local variable of the same name.

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   params [element1, element2, ...]

Parameters:
:   elementN: [String](String "String") or [Array](Array "Array")

    * [String](String "String"):name of the [private](private "private") variable (must begin with underscore _, e.g. "_myVar", or can be an empty string "", in which case the element is skipped)
    * [Array](Array "Array") with [variableName, defaultValue, expectedDataTypes, expectedArrayCount]
      + variableName: [String](String "String") - name of a [private](private "private") variable (must begin with underscore _, e.g. "_myVar")
      + defaultValue: [Anything](Anything "Anything") - default value to return if input element is undefined, of the wrong type or of the wrong size (if array).
      + expectedDataTypes: [Array](Array "Array") of direct [Data Types](offline_stub "Category:Data Types") - (Optional) checks if passed value is one of listed Data Types. If not, default value is used instead. Empty array [] means every data type is accepted.
      + expectedArrayCount: [Number](Number "Number") or [Array](Array "Array") - (Optional) a single size or array of sizes. If passed input value is an array, checks that it has a certain number of elements. If not, default value is used instead. Empty array [] means any size is accepted.

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if error occurred or default value has been used, otherwise [true](true "true")

### Alternative Syntax

Syntax:
:   argument params [element1, element2, ...]

Parameters:
:   argument: [Anything](Anything "Anything") - a usual array of params is expected. If a non-array argument is passed, it will be converted to 1 element array
:   elementN: [String](String "String") or [Array](Array "Array")

    * [String](String "String"):name of the [private](private "private") variable (must begin with underscore _, e.g. "_myVar", or can be an empty string "", in which case the element is skipped)
    * [Array](Array "Array") with [variableName, defaultValue, expectedDataTypes, expectedArrayCount]
      + variableName: [String](String "String") - name of a [private](private "private") variable (must begin with underscore _, e.g. "_myVar")
      + defaultValue: [Anything](Anything "Anything") - default value to return if input element is undefined, of the wrong type or of the wrong size (if array).
      + expectedDataTypes: [Array](Array "Array") of direct [Data Types](offline_stub "Category:Data Types") - (Optional) checks if passed value is one of listed Data Types. If not, default value is used instead. Empty array [] means every data type is accepted.
      + expectedArrayCount: [Number](Number "Number") or [Array](Array "Array") - (Optional) a single size or array of sizes. If passed input value is an array, checks that it has a certain number of elements. If not, default value is used instead. Empty array [] means any size is accepted.

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if error occurred or default value has been used, otherwise [true](true "true")

### Examples

Example 1:
:   [1, 2, 3] <call> {
    <private> ["_one", "_two", "_three"];
    _one [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _two [=](a___b) [_this](Magic_Variables#this) <select> 1;
    _three [=](a___b) [_this](Magic_Variables#this) <select> 2;
    // ...
    };
    // Same as above, only using params
    [1, 2, 3] <call> {
    params ["_one", "_two", "_three"];
    // ...
    };

Example 2:
:   [123] <call> {
    params ["_myvar"];
    };
    // Below would produce the same result as above
    123 <call> {
    params ["_myvar"];
    };

Example 3:
:   Skipping some array elements:

    <position> <player> params ["", "", "_z"];
    <if> (_z [>](a_greater_b) 10) <then> {
    <hint> "YOU ARE FLYING!";
    };

Example 4:
:   [1, <nil>, 2] params ["_var1", "_var2", "_var3"];
    // All 3 variables are made private but only _var1 and _var3 are defined
    [1, <nil>, 2] params ["_var1", ["_var2", 23], "_var3"];
    // All 3 variables are private and defined

Example 5:
:   [1, 2] <call> {
    <if> ([!](__a)params ["_var1", "_var2", ["_var3", <true>, [<true>]]]) <exitWith> {
    <hint> <str> [_var1, _var2, _var3];
    };
    };
    // The hint shows [1,2,true]
    // Script exits, default value was used due to missing value
    [1, 2, 3] <call> {
    <if> ([!](__a)params ["_var1", "_var2", ["_var3", <true>, [<true>]]]) <exitWith> {
    <hint> <str> [_var1, _var2, _var3];
    };
    };
    // The hint shows [1,2,true]
    // Script exits, default value was used due incorrect value type

Example 6:
:   [1, "ok", [1, 2, 3]] <call> {
    <if> ([!](__a)params [
    ["_var1", 0, [0]],
    ["_var2", "", [""]],
    ["_var3", [0,0,0], [[], <objNull>, 0], [2,3]]
    ]) <exitWith> {};
    <hint> "ok";
    };
    // Passes validation
    [1, 2, [3, 4, 5]] <call> {
    <if> ([!](__a)params ["_var1", "_var2", ["_var3", [], [[], <objNull>, 0], 0]]) <exitWith> {};
    <hint> "ok";
    };
    // Fails, because passed array is expected to be of 0 length, i.e. empty

Example 8:
:   [1, 2, 3, [4, 5, 6]] <call> {
    params ["_one", "_two", "_three"];
    [_this](Magic_Variables#this) <select> 3 params ["_four", "_five", "_six"];
    };

Example 9:
:   {
    [_x](Magic_Variables#x) params ["_group", "_index"];
    // ...
    } <forEach> <waypoints> <group> <player>;
    fn_someFnc [=](a___b) {
    params ["_position", ["_direction", 0], ["_name", ""]];
    // Extract the x, y, and z from "_position" array:
    _position params ["_x", "_y", "_z"];
    // ...
    };
    [<position> <player>, <direction> <player>, <name> <player>] <call> fn_someFnc;

Example 10:
:   <player> <addEventHandler> ["HitPart", {
    [_this](Magic_Variables#this) <select> 0 params ["_target", "_shooter", "_projectile"];
    }];

### Additional Information

See also:
:   [param](param "param") [select](select "select") # [_this](this "this") [isEqualTypeAll](isEqualTypeAll "isEqualTypeAll") [isEqualType](isEqualType "isEqualType") [isEqualTypeParams](isEqualTypeParams "isEqualTypeParams") [isEqualTypeArray](isEqualTypeArray "isEqualTypeArray") [isEqualTypeAny](isEqualTypeAny "isEqualTypeAny")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=params&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Nov 03, 2016 - 04:07 (UTC)
:   With a function only taking one Parameter, it doesn't matter whether the parameter is in an array or not:  
    Example:

    1 <call> {
    params [["_number",0, [0]]];
    };

    or

    [1] <call> {
    params [["_number",0, [0]]];
    };

    But when the one Parameter is an array that parameter has to be inside of an array when the function is called  
    Example:

    [1, 2] <call> {
    params [["_array", [], [[]], 2]];
    }; // Fails
    [[1,2]] <call> {
    params [["_array", [], [[]], 2]];
    }; // Succeeds

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Jul 04, 2019 - 16:54 (UTC)
:   It is valid to redefine the [_this](Magic_Variables#this "Magic Variables") variable and use params again like this:

    [1, 2, [3, 4]] <call> {
    params ["_one", "_two", "_this"];
    params ["_three", "_four"];
    };

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Nov 01, 2021 - 16:00 (UTC)
:   Here's how to validate [HashMap](HashMap "HashMap") parameters:

    _myHashMap [=](a___b) <createHashMapFromArray> [["a",1],["b",2],["c",3]];
    [_myHashMap] <call> {
    params [["_theHashMap",<createHashMap>,[<createHashMap>]]];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=params&oldid=377705>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")