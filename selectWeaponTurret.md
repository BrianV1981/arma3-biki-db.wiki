From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.12") [1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")

Hover & click on the images for description

### Description

Description:
:   Selects the given weapon on the specified turret. Use turret path [-1] for the driver's turret.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle selectWeaponTurret [weapon, turretPath, muzzle, firemode]

Parameters:
:   vehicle: [Object](Object "Object")
:   weapon: [String](String "String") - weapon class name or (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")) muzzle class name
:   turretPath: [Turret Path](Turret_Path "Turret Path")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   muzzle: [String](String "String") - (Optional) muzzle name

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   firemode: [String](String "String") - (Optional) firemode name

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   MBT_Kuma selectWeaponTurret ["LMG_coax",[0]];

Example 2:
:   Kamysh selectWeaponTurret ["missiles_titan", [0], "missiles_titan", "topdown"];

### Additional Information

See also:
:   [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [weaponState](weaponState "weaponState") [turretLocal](turretLocal "turretLocal") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [magazinesTurret](magazinesTurret "magazinesTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [currentMagazineDetailTurret](currentMagazineDetailTurret "currentMagazineDetailTurret") [currentMagazineTurret](currentMagazineTurret "currentMagazineTurret") [currentWeaponTurret](currentWeaponTurret "currentWeaponTurret") [addWeaponTurret](addWeaponTurret "addWeaponTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectWeaponTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Feb 13, 2017 - 16:54 (UTC)
:   The command will treat weapon or muzzle param like a weapon first. If no such weapon is found then it will try to find muzzle with such name. For example AMV-7 Marshall APC has main gun "autocannon_40mm_CTWS" which has 2 muzzles "HE" and "AP". Default muzzle is "HE". So if you try to select weapon by the name "autocannon_40mm_CTWS" you will always get "HE" muzzle selected. However if you pass "AP" as param, it will correctly select "AP" muzzle, since no "AP" weapon exists on this turret it will continue searching for a muzzle with this name and will find it eventually.

Retrieved from "<https://community.bistudio.com/wiki?title=selectWeaponTurret&oldid=377503>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")