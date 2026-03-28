From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Returns all vehicle turrets from config with options. Does what [allTurrets](allTurrets "allTurrets") command does, except the param is vehicle's config classname.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   vehicleClass call BIS_fnc_allTurrets

Parameters:
:   vehicleClass: [String](String "String") - classname of the vehicle

Return Value:
:   [Array](Array "Array") of turret paths

### Alternative Syntax

Syntax:
:   [vehicleClass, personTurrets] call BIS_fnc_allTurrets

Parameters:
:   vehicleClass: [String](String "String") - classname of the vehicle
:   personTurrets: [Boolean](Boolean "Boolean") - [true](true "true") to include FFV (firing from vehicle) turrets, [false](false "false") to exclude them

Return Value:
:   [Array](Array "Array")

### Examples

Example 1:
:   <private> _allTurrets [=](a___b) "C_Offroad_01_F" <call> BIS_fnc_allTurrets; // []

Example 2:
:   <private> _allTurrets [=](a___b) ["C_Offroad_01_F", <true>] <call> BIS_fnc_allTurrets; // [[0],[1],[2],[3]]

Example 3:
:   <private> _allTurrets [=](a___b) ["C_Offroad_01_F", <false>] <call> BIS_fnc_allTurrets; // []

### Additional Information

See also:
:   [allTurrets](allTurrets "allTurrets") [BIS_fnc_getTurrets](BIS_fnc_getTurrets "BIS fnc getTurrets") [BIS_fnc_turretConfig](BIS_fnc_turretConfig "BIS fnc turretConfig") [BIS_fnc_vehicleCrewTurrets](BIS_fnc_vehicleCrewTurrets "BIS fnc vehicleCrewTurrets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_allTurrets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_allTurrets&oldid=324061>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")