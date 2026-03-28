From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Load a script parameter. See [Arma 3: Functions Library](Arma_3__Functions_Library#Loading_Parameters "Arma 3: Functions Library") for detailed description.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Use [param](param "param") or [params](params "params") commands instead.

Execution:
:   [call](call "call")

Groups:
:   [Arrays](offline_stub "Category:Function Group: Arrays")

### Syntax

Syntax:
:   [input, index, defaultValue, dataTypes, requiredCount] call BIS_fnc_param

Parameters:
:   input: [Array](Array "Array") - list of params
:   index: [Number](Number "Number") - selected index
:   defaultValue: [Anything](Anything "Anything") - (Optional, default [Nothing](Nothing "Nothing")) default param (used when param is missing or of wrong type).  
    You can overload default value by declaring variable *BIS_fnc_<functionName>_<index>* in [Namespace](Namespace "Namespace") where BIS_fnc_param is called from.  
    [BIS_fnc_paramIn](BIS_fnc_paramIn "BIS fnc paramIn") is a variant of the function with overloading disabled.
:   dataTypes: [Array](Array "Array") - (Optional, default [Anything](Anything "Anything")) list of allowed type examples (e.g. ["",[],0,[objNull](objNull "objNull")])
:   requiredCount: [Number](Number "Number") or [Array](Array "Array") - (Optional) if value is Array, checks if it has required number of elements

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   _target [=](a___b) [[_this](Magic_Variables#this), 0, <objNull>, [<objNull>,[]], [2,3]] <call> BIS_fnc_param;

    * if (_this select 0) is not defined, default objnull is used.
    * if (_this select 0) is defined, but is neither of type [Object](Object "Object") nor [Array](Array "Array"), error message is logged and default [objNull](objNull "objNull") is used.
    * if (_this select 0) and is [Array](Array "Array"), but it is count is neither 2 nor 3, error message is logged and default [objNull](objNull "objNull") is used.

Example 2:
:   _answer [=](a___b) [[_this](Magic_Variables#this), 1, 42] <call> BIS_fnc_param;

    - if (_this select 1) is not defined, default 42 is used.
    - no limit for data types or number of elements exists.

### Additional Information

See also:
:   [BIS_fnc_paramIn](BIS_fnc_paramIn "BIS fnc paramIn") [param](param "param") [params](params "params")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_param&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Sep 06, 2014 - 21:55 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.28") [1.28](offline_stub "Category:Introduced with Arma 3 version 1.28") Use [BIS_fnc_paramIn](BIS_fnc_paramIn "BIS fnc paramIn") to load private path from parent parameters (loaded by BIS_fnc_param)

    <private> ["_parent", "_child0", "_child1"];
    _parent [=](a___b) [[_this](Magic_Variables#this), 0, [], [[]]] <call> BIS_fnc_param;
    _child0 [=](a___b) [_parent, 0, <missionNamespace>, [<missionNamespace>, <grpNull>, <objNull>]] <call> <BIS_fnc_paramIn>;
    _child1 [=](a___b) [_parent, 1, "", [""]] <call> <BIS_fnc_paramIn>;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_param&oldid=349153>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Arrays](offline_stub "Category:Function Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")