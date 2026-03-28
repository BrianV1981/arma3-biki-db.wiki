From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52") [1.52](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.52")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Removes all magazines of the given type from given vehicle. Use turret path [-1] for driver's turret.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle removeMagazinesTurret [magazineName, turretPath]

Parameters:
:   vehicle: [Object](Object "Object")
:   magazineName: [String](String "String")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> removeMagazinesTurret ["60rnd_CMFlareMagazine", [-1]];

Example 2:
:   _tank removeMagazinesTurret ["20Rnd_120mmSABOT_M1A2", [0]];

### Additional Information

See also:
:   [removeAllMagazinesTurret](removeAllMagazinesTurret "removeAllMagazinesTurret") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [removeAllMagazines](removeAllMagazines "removeAllMagazines") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [addWeaponTurret](addWeaponTurret "addWeaponTurret") [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [turretLocal](turretLocal "turretLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=removeMagazinesTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kylania](offline_stub "User:Kylania") - [c](offline_stub "Special:Contributions/Kylania")
:   Posted on Jul 30, 2011 - 18:42 (UTC)
:   Here's how you would remove all machine gun ammo from an M1A2 TUSK:  
    remove the gunner's M240 ammo.

    [this](Magic_Variables#this_2) removeMagazinesTurret ["1200Rnd_762x51_M240", [0]];

    remove the commander's M2 ammo.

    [this](Magic_Variables#this_2) removeMagazinesTurret ["100Rnd_127x99_M2", [0, 0]];

    remove the loader's M240 ammo.

    [this](Magic_Variables#this_2) removeMagazinesTurret ["100Rnd_762x51_M240", [0, 1]];

Retrieved from "<https://community.bistudio.com/wiki?title=removeMagazinesTurret&oldid=377499>"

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