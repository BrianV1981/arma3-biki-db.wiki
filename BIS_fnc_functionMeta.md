From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns function's meta data.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   functionName call BIS_fnc_functionMeta

Parameters:
:   functionName: [String](String "String") - (Optional, default parent function's name) function name, e.g., "[BIS_fnc_stalk](BIS_fnc_stalk "BIS fnc stalk")"

Return Value:
:   [Array](Array "Array") to format [fileLocation, extension, headerType, preInit, postInit, recompile, game, category, name]:

    * fileLocation: [String](String "String")
    * extension: [String](String "String") - to format ".extension", e.g ".sqf", ".fsm"
    * headerType: [Number](Number "Number") - one of:
      + 0: No Debug - header saves parent script name and current script name into variables
      + 1: Save script Map - header additionaly save an array of all parent scripts into variable
      + 2: Save and log script map - apart from saving into variable, script map is also logged through debugLog
    * preInit: [Boolean](Boolean "Boolean")
    * postInit: [Boolean](Boolean "Boolean")
    * recompile: [Boolean](Boolean "Boolean")
    * game: [String](String "String")
    * category: [String](String "String")
    * name: [String](String "String") - simple name, without TAG_fnc

### Examples

Example 1:
:   // returns ["A3\functions_f\Debug\fn_functionMeta.sqf", ".sqf", 0, false, false, false, "A3", "Debug", "functionMeta"]
    "BIS_fnc_functionMeta" <call> BIS_fnc_functionMeta;

Example 2:
:   // returns ["", "", 0, false, false, false, "", "", ""]
    "unknownFunction" <call> BIS_fnc_functionMeta;

### Additional Information

See also:
:   [Diagnostic Functions](offline_stub "Category:Function Group: Diagnostic") [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_functionMeta&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_functionMeta&oldid=330725>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")