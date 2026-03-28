From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the rotation and elevation limits for the given turret. The limits are relative to model orientation of the turret. For example to allow 360 degree turning it is enough to set turn limits to (-180, 180). The limits can only be set within the limits defined in config and cannot exceed them. To reset to config defaults pass the turret argument only (Example 2).

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle setTurretLimits [turret, minTurn, maxTurn, minElev, maxElev, soft]

Parameters:
:   vehicle: [Object](Object "Object") - vehicle the turret belongs to
:   turret: [Turret Path](Turret_Path "Turret Path") - turret path
:   minTurn: [Number](Number "Number") - from 0 to -angle in degrees (left)
:   maxTurn: [Number](Number "Number") - from 0 to +angle in degrees (right)
:   minElev: [Number](Number "Number") - from 0 to -angle in degrees (down)
:   maxElev: [Number](Number "Number") - from 0 to +angle in degrees (up)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
:   soft: [Boolean](Boolean "Boolean") - (Optional) [true](true "true") to gradually move turret to the new limits (if turret is currenty oriented out of new limts). [false](false "false") to snap to the new limits. Default: [false](false "false")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   vehicle setTurretLimits [turret]

Parameters:
:   turret: [Turret Path](Turret_Path "Turret Path") - turret path (to reset)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   m2 setTurretLimits [[0], -45, 45, -10, 10];

Example 2:
:   m2 setTurretLimits [[0]]; //reset

Example 3:
:   m2 setTurretLimits [[0], -45, 45, -10, 10, <true>];

### Additional Information

See also:
:   [getTurretLimits](getTurretLimits "getTurretLimits") [setTurretOpticsMode](setTurretOpticsMode "setTurretOpticsMode") [turretLocal](turretLocal "turretLocal") [selectWeaponTurret](selectWeaponTurret "selectWeaponTurret") [lockCameraTo](lockCameraTo "lockCameraTo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTurretLimits&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setTurretLimits&oldid=378029>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")