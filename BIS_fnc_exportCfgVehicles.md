From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Export list of objects for Community Wiki ([Assets](offline_stub "Category:Arma 3: Assets")).

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [mode,sides,classes,useAI] call BIS_fnc_exportCfgVehicles

Parameters:
:   mode: [String](String "String") - mode, can be one of:

    * "config" - copy the objects table to clipboard
    * "screenshots" - create objects one by one and take their screenshot. Works only on "[Render](Render_Worlds "Render Worlds")" terrain.
    * "screenshotsTest" - create objects one by one without taking screen (to verify everything is ok)
:   sides: [Array](Array "Array") of [Sides](Side "Side") - only objects of these sides will be used
:   classes: [Arrayof](Array "Array") [Strings](String "String")- list of CfgPatches classes. Only objects belonging to these addons will be used
:   useAI: [Boolean](Boolean "Boolean") - true to use only AI units (soldiers, vehicles), false to use empty ones

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [] <call> BIS_fnc_exportCfgVehicles;

Example 2:
:   ["config", [3], ["A3_Characters_F_Beta","A3_Characters_F_EPA","A3_Characters_F_EPB"], <true>] <call> BIS_fnc_exportCfgVehicles;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgVehicles&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportCfgVehicles&oldid=327104>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")