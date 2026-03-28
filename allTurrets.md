From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   Returns array of available turret paths from vehicle object.

    ⓘ

    * to look up turrets from config, use [BIS_fnc_allTurrets](BIS_fnc_allTurrets "BIS fnc allTurrets")
    * to get config from turret path, use [BIS_fnc_turretConfig](BIS_fnc_turretConfig "BIS fnc turretConfig")

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   allTurrets vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") format [Turret Path](Turret_Path "Turret Path")

### Alternative Syntax

Syntax:
:   allTurrets [vehicle, includeFFV]

Parameters:
:   vehicle: [Object](Object "Object")
:   includeFFV: [Boolean](Boolean "Boolean") - [true](true "true") to include FFV (Firing From Vehicle) positions, [false](false "false") to exclude them

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") format [Turret Path](Turret_Path "Turret Path")

### Examples

Example 1:
:   _turretPaths [=](a___b) allTurrets _mySlammerUP; // [[0],[0,0]]
    _turretPaths [=](a___b) allTurrets [_mySlammerUP, <true>]; // [[0],[0,0]] <- commander turret is also an FFV turret
    _turretPaths [=](a___b) allTurrets [_mySlammerUP, <false>]; // [[0]]

Example 2:
:   Return FFV turrets only:

    _FFVTurrets [=](a___b) allTurrets [tank, <true>] <-> allTurrets [tank, <false>];

### Additional Information

See also:
:   [moveInTurret](moveInTurret "moveInTurret") [enablePersonTurret](enablePersonTurret "enablePersonTurret") [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") [fullCrew](fullCrew "fullCrew") [turretUnit](turretUnit "turretUnit") [turretLocal](turretLocal "turretLocal") [turretOwner](turretOwner "turretOwner") [BIS_fnc_allTurrets](BIS_fnc_allTurrets "BIS fnc allTurrets") [BIS_fnc_turretConfig](BIS_fnc_turretConfig "BIS fnc turretConfig")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allTurrets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Apr 13, 2016 - 19:13 (UTC)
:   The first syntax (vehicle only without boolean) will include commander turrets like in the example, and does not include actual FFV turrets like offroad back seats, as expected.  
    Also, the driver turret [-1] is never included in the results, which can be solved as follows:

    _paths [=](a___b) [[-1]] [+](_) allTurrets _vehicle;

Retrieved from "<https://community.bistudio.com/wiki?title=allTurrets&oldid=363598>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")