From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.36") [1.36](offline_stub "Category:Introduced with Arma 3 version 1.36")

Hover & click on the images for description

### Description

Description:
:   Scan config paths and return min and max values for each property.  
    Can be used only for properties of type [Number](Number "Number") and [Array](Array "Array") (value is considered to be the geometric mean of all numbers in the array).

Execution:
:   [call](call "call")

Groups:
:   [Configs](offline_stub "Category:Function Group: Configs")

### Syntax

Syntax:
:   [paths, properties, propertyTypes, propertyDefaults] call BIS_fnc_configExtremes

Parameters:
:   paths: [Array](Array "Array") of [Configs](Config "Config") - paths to be scanned.
:   properties: [Array](Array "Array") of [Strings](String "String") - class names of properties to be evaluated.
:   propertyTypes: [Array](Array "Array") of [Booleans](Boolean "Boolean") - (Optional, default [false](false "false")) whether the property at the respective index should be evaluated and returned as a [logarithmic](log "log") number
:   propertyDefaults: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default 0) value to be used in cases where the property at the respective index is not defined

Return Value:
:   [Array](Array "Array") - [minValues, maxValues] where minValues and maxValues are arrays respective to the properties array.

### Examples

Example 1:
:   <private> _paths [=](a___b) [<configFile> [>>](config_greater_greater_name) "CfgWeapons"] <call> <BIS_fnc_returnChildren>;
    [_paths, ["maxRange", "reloadTime"]] <call> BIS_fnc_configExtremes;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_configExtremes&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_configExtremes&oldid=327750>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.36](offline_stub "Category:Introduced with Arma 3 version 1.36")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Configs](offline_stub "Category:Function Group: Configs")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")