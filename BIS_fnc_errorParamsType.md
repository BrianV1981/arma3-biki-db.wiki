From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Displays a parameter type error message (using [BIS_fnc_error](BIS_fnc_error "BIS fnc error")) explaining the problem.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [value, method, expected] call BIS_fnc_errorParamsType

Parameters:
:   **value**: [Anything](Anything "Anything") - (Optional, default [nil](nil "nil")) value received.
:   **method**: [String](String "String") - (Optional, default "") validation method, can be one of:

    * "isEqualType"
    * "isEqualTypeArray"
    * "isEqualTypeAll"
    * "isEqualTypeAny"
    * "isEqualTypeParams"
:   **expected** (Optional, default: [nil](nil "nil")): [Anything](Anything "Anything") - expected type.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // show error and abort if input is not of type ARRAY:
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualType> []) <exitWith> { [[_this](Magic_Variables#this), "isEqualType", []] <call> BIS_fnc_errorParamsType; };

Example 2:
:   // show error and abort if array input is not in format [SCALAR, STRING, BOOL]:
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualTypeArray> [0, "", <true>]) <exitWith> { [[_this](Magic_Variables#this), "isEqualTypeArray", [0, "", <true>]] <call> BIS_fnc_errorParamsType; };

Example 3:
:   // show error and abort if array input is not in format [BOOL, BOOL, BOOL, ...]:
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualTypeAll> <true>) <exitWith> { [[_this](Magic_Variables#this), "isEqualTypeAll", <true>] <call> BIS_fnc_errorParamsType; };

Example 4:
:   // show error and abort if input is neither ARRAY nor OBJECT:
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualTypeAny> [[], <objNull>]) <exitWith> { [[_this](Magic_Variables#this), "isEqualTypeAny", [[], <objNull>]] <call> BIS_fnc_errorParamsType; };

Example 5:
:   // show error and abort if input is neither of type ARRAY nor array in format [SCALAR, ARRAY, <ANYTHING>, OBJECT]:
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualTypeParams> [0, [], <nil>, <objNull>]) <exitWith> { [[_this](Magic_Variables#this), "isEqualTypeParams", [0, [], <nil>, <objNull>]] <call> BIS_fnc_errorParamsType; };

### Additional Information

See also:
:   [BIS_fnc_error](BIS_fnc_error "BIS fnc error")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_errorParamsType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_errorParamsType&oldid=348544>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")