From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.64") [1.64](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.64")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a weapon to the turret. Use turret path [-1] for driver's turret.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle addWeaponTurret [weaponName, turretPath]

Parameters:
:   vehicle: [Object](Object "Object")
:   weaponName: [String](String "String")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _tank addWeaponTurret ["LMG_M200", [0,0]];

### Additional Information

See also:
:   [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [turretLocal](turretLocal "turretLocal") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [currentMagazineDetailTurret](currentMagazineDetailTurret "currentMagazineDetailTurret") [currentMagazineTurret](currentMagazineTurret "currentMagazineTurret") [currentWeaponTurret](currentWeaponTurret "currentWeaponTurret") [selectWeaponTurret](selectWeaponTurret "selectWeaponTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addWeaponTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Jun 03, 2021 - 12:05 (UTC)
:   You can find out the turret path by entering the turret and checking with

    <assignedVehicleRole> <player>;

Retrieved from "<https://community.bistudio.com/wiki?title=addWeaponTurret&oldid=377484>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")