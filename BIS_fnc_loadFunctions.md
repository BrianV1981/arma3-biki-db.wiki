From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Compile scripts and save them into globally available functions. Defines [_fnc_scriptName](fnc_scriptName "fnc scriptName") variable.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [fileDirectory, prefix, nameVars, global] call BIS_fnc_loadFunctions

Parameters:
:   fileDirectory: [String](String "String") - script path
:   prefix: [String](String "String") - variable prefix

    ⓘ

    "BIS_fnc_" prefix is reserved and cannot be used.
:   nameVars: [Array](Array "Array") of [Strings](String "String") **or** [Array](Array "Array") of [Array](Array "Array") - list of variables to be declared.

    * [Array](Array "Array") of [Strings](String "String") to format [variable, variable, …] - final variable is prefix + variable, loaded from path + variable + ".sqf"
    * [Array](Array "Array") of [Array](Array "Array") to format [[variable, fileName], [variable, fileName], …] - final variable is prefix + variable, loaded from path + fileName + ".sqf"
:   global: [Boolean](Boolean "Boolean") - [true](true "true") for global persistent execution on all clients

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   ["scripts\myDir\", "MY_fnc_", ["script1", "script2"], <true>] <call> BIS_fnc_loadFunctions;

Example 2:
:   ["scripts\myDir\", "MY_fnc_", [["script1", "script1file"], ["script2", "script2file"]], <false>] <call> BIS_fnc_loadFunctions;

### Additional Information

See also:
:   [compile](compile "compile") [compileFinal](compileFinal "compileFinal") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_loadFunctions&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_loadFunctions&oldid=352078>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")