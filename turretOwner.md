From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.38") [1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns id of the turret's [owner](owner "owner"). Returns 0 on non-server and SP.

Multiplayer:
:   A vehicle turret will change locality when player gunner gets in it, just like vehicle changes locality when player driver gets in it. Many commands for turrets work only where turret is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"). When gunner leaves turret it is supposed to change locality to the locality of the vehicle. A vehicle can have one [owner](owner "owner") while turrets have different [owners](owner "owner").

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle turretOwner turretPath

Parameters:
:   vehicle: [Object](Object "Object")
:   turretPath: [Turret Path](Turret_Path "Turret Path") - since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") [-1] (driver) is supported

Return Value:
:   [Number](Number "Number") - [owner](owner "owner") id

### Examples

Example 1:
:   _ownerId [=](a___b) <vehicle> <player> turretOwner [0];

### Additional Information

See also:
:   [owner](owner "owner") [setOwner](setOwner "setOwner") [turretLocal](turretLocal "turretLocal") [setVehicleAmmo](setVehicleAmmo "setVehicleAmmo") [setVehicleAmmoDef](setVehicleAmmoDef "setVehicleAmmoDef") [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [addWeaponTurret](addWeaponTurret "addWeaponTurret") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [currentMagazineDetailTurret](currentMagazineDetailTurret "currentMagazineDetailTurret") [currentMagazineTurret](currentMagazineTurret "currentMagazineTurret") [currentWeaponTurret](currentWeaponTurret "currentWeaponTurret") [selectWeaponTurret](selectWeaponTurret "selectWeaponTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=turretOwner&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=turretOwner&oldid=377490>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")