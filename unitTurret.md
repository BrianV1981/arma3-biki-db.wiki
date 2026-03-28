From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns the turret path the given vehicle's gunner is in.
    To get the turret's unit see [turretUnit](turretUnit "turretUnit").

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle unitTurret gunner

Parameters:
:   vehicle: [Object](Object "Object")
:   gunner: [Object](Object "Object")

Return Value:
:   [Turret Path](Turret_Path "Turret Path")
    - [-1] is returned if the [gunner](gunner "gunner") is also the [driver](driver "driver").
    When no units are in any of vehicle's turret, empty array [] is returned.

### Examples

Example 1:
:   _vehicle unitTurret _gunner;

Example 2:
:   <vehicle> <player> unitTurret <player>;

### Additional Information

See also:
:   [turretUnit](turretUnit "turretUnit") [driver](driver "driver") [gunner](gunner "gunner") [commander](commander "commander") [effectiveCommander](effectiveCommander "effectiveCommander") [currentPilot](currentPilot "currentPilot") [moveInTurret](moveInTurret "moveInTurret") [assignAsTurret](assignAsTurret "assignAsTurret") [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") [lockedTurret](lockedTurret "lockedTurret") [isTurnedOut](isTurnedOut "isTurnedOut")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=unitTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=unitTurret&oldid=377504>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")