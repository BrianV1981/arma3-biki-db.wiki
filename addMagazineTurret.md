From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52") [1.52](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a magazine to the turret. Use turret path [-1] for driver's turret.

    ⚠

    Invalid combinations may be created by using this command, for example by adding 20 grenades. In these cases, behaviour is undefined.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle addMagazineTurret [magazineName, turretPath, ammoCount]

Parameters:
:   vehicle: [Object](Object "Object")
:   magazineName: [String](String "String")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
:   ammoCount: [Number](Number "Number") - (Optional, default 0) desired ammo count

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _tank addMagazineTurret ["SmokeLauncherMag", [0,0]];

Example 2:
:   _tank addMagazineTurret ["20Rnd_120mmSABOT_M1A2", [0]];

Example 3:
:   _tank addMagazineTurret ["20Rnd_120mmSABOT_M1A2", [0], 10]; // add magazine with 10 rounds

### Additional Information

See also:
:   [addMagazinesTurret](addMagazinesTurret "addMagazinesTurret") [addMagazineGlobal](addMagazineGlobal "addMagazineGlobal") [addMagazine](addMagazine "addMagazine") [loadMagazine](loadMagazine "loadMagazine") [addMagazines](addMagazines "addMagazines") [addMagazineCargo](addMagazineCargo "addMagazineCargo") [addMagazineCargoGlobal](addMagazineCargoGlobal "addMagazineCargoGlobal") [addMagazinePool](addMagazinePool "addMagazinePool") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [addMagazineAmmoCargo](addMagazineAmmoCargo "addMagazineAmmoCargo") [addWeaponTurret](addWeaponTurret "addWeaponTurret") [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [turretLocal](turretLocal "turretLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMagazineTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addMagazineTurret&oldid=377495>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.52](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")