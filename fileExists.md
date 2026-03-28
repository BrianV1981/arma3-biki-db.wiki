From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Checks if file on given path exists. Uses same path resolve code as [loadFile](loadFile "loadFile").

    ⓘ

    Absolute paths are not supported, such as those generated using [getMissionPath](getMissionPath "getMissionPath"). Attempting to check an absolute path will result in this error in [RPT](RPT "RPT") logs:
    Invalid path (only relative paths supported): 'C:\...'

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   fileExists path

Parameters:
:   path: [String](String "String") - path to file

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if it exists, otherwise [false](false "false")

### Examples

Example 1:
:   fileExists "\a3\mySuperPath\bestFileEver.paa"; // returns false

Example 2:
:   <private> _path [=](a___b) "a3\functions_f_mp_mark\revive\_addaction_revive.inc";
    <if> (fileExists _path) <then> { <loadFile> _path } <else> { <diag_log> <format> ["File (%1) does not exist!", _path] };

Example 3:
:   // Sometimes it might be better to check if a file exists instead of checking if path is empty ("")
    <private> _class [=](a___b) "ModuleObjectiveRaceFinish_F";
    <private> _picture [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) "editorPreview");
    <if> [!](__a)(fileExists _picture) <then> { _picture [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) "portrait") };
    <if> [!](__a)(fileExists _picture) <then> { _picture [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) "icon") };
    <if> [!](__a)(fileExists _picture) <then> { _picture [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) "picture") };
    <if> [!](__a)(fileExists _picture) <then> { <systemChat> "No valid picture found!" } <else> { <systemChat> _picture };

### Additional Information

See also:
:   [loadFile](loadFile "loadFile") [preprocessFile](preprocessFile "preprocessFile") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fileExists&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Jan 01, 2022 - 16:29 (UTC)
:   Returns [true](true "true") for empty strings: fileExists ""; // true

Retrieved from "<https://community.bistudio.com/wiki?title=fileExists&oldid=352073>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")