From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns config path to given entry in given format.

Execution:
:   [call](call "call")

Groups:
:   [Configs](offline_stub "Category:Function Group: Configs")

### Syntax

Syntax:
:   [config, format, strict] call BIS_fnc_configPath

Parameters:
:   config: [Array](Array "Array"), [String](String "String") or [Config](Config "Config") - input config
:   format: [Array](Array "Array"), [String](String "String") or [Config](Config "Config") - (Optional, default [] or <configNull> if *config* is [Array](Array "Array") - see [Example 1](#Example_1)) desired format of output
:   strict: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if false, the function will not attempt to construct a valid config before certain format conversions (see [Example 2](#Example_2)).
    Set this param to [true](true "true") to invoke the strict mode

Return Value:
:   [Array](Array "Array"), [String](String "String") or [Config](Config "Config")

### Examples

Example 1:
:   ["configFile >> ""CfgVehicles"" >> ""Car"""] <call> BIS_fnc_configPath; // ["configFile","CfgVehicles","Car"]

Example 2:
:   [["mary", "had", "a", "little", "lamb"], ""] <call> BIS_fnc_configPath; // "mary >> ""had"" >> ""a"" >> ""little"" >> ""lamb"""

Example 3:
:   [["configFile","CfgVehicles","Car"]] <call> BIS_fnc_configPath; // bin\config.cpp/CfgVehicles/Car

Example 4:
:   ["bin\config.cpp/CfgVehicles/Car"] <call> BIS_fnc_configPath; // ["configFile","CfgVehicles","Car"]

Example 5:
:   [<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Car", ""] <call> BIS_fnc_configPath; // "configFile >> ""CfgVehicles"" >> ""Car"""

Example 6:
:   ["bin\config.cpp/CfgVehicles/Car", "", <true>] <call> BIS_fnc_configPath; // "configFile >> ""CfgVehicles"" >> ""Car"""

Example 7:
:   ["bin\config.cpp/CfgVehicles/Car", ""] <call> BIS_fnc_configPath; // "bin\config.cpp/CfgVehicles/Car"

Example 8:
:   [["mary", "had", "a", "little", "lamb"], "", <true>] <call> BIS_fnc_configPath; // "" invalid config

### Additional Information

See also:
:   [configHierarchy](configHierarchy "configHierarchy")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_configPath&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_configPath&oldid=327973>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Configs](offline_stub "Category:Function Group: Configs")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")