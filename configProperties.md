From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.36") [1.36](offline_stub "Category:Introduced with Arma 3 version 1.36")

Hover & click on the images for description

### Description

Description:
:   Returns an array of config entries that meet the criteria in the condition code. The command iterates through available classes and config properties for given config entry.
    Current looked at config is stored in _x variable (similar to alternative [count](count "count") command implementation).
    The condition has to return [true](true "true") in order for the looked at property to be added to the resulting array. This command is a bit slower than [configClasses](configClasses "configClasses") but allows to access inherited entries.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   configProperties [config, condition, inherit]

Parameters:
:   config: [Config](Config "Config") - config entry to search
:   condition: [String](String "String") - (Optional, default "true") expression, which if returns [true](true "true"), adds current property to result

    ⚠

    * The condition code passed to configProperties should only be used for **simple filter expressions** and nothing more.
    * Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") the following conditions are optimised for performance:
      + "true" (omitted condition)
      + "isClass _x"
      + "isClass _x && (...)"
:   inherit: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) include inherited properties

Return Value:
:   [Array](Array "Array") of [Configs](Config "Config")

### Examples

Example 1:
:   _configs [=](a___b) configProperties [<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "O_Truck_02_box_F"];

Example 2:
:   _configs [=](a___b) configProperties [<configFile> [>>](config_greater_greater_name) "RscText", "true", <true>];

Example 3:
:   Get all hitpoints of a truck:

    _hitPoints [=](a___b) [];
    _hitPointsCfgs [=](a___b) configProperties [
    <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "O_Truck_02_box_F" [>>](config_greater_greater_name) "HitPoints",
    "true",
    <true>
    ];
    <hint> <str> _hitPointsCfgs;

### Additional Information

See also:
:   [Config](Config "Config") [configFile](configFile "configFile") [missionConfigFile](missionConfigFile "missionConfigFile") [configClasses](configClasses "configClasses") [configHierarchy](configHierarchy "configHierarchy")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=configProperties&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=configProperties&oldid=377082>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.36](offline_stub "Category:Introduced with Arma 3 version 1.36")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")